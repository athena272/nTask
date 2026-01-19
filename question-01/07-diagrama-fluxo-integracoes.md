# Diagrama de Fluxo de Integrações Externas

Este diagrama ilustra como o nTask e seus módulos interagem com os sistemas externos.

```mermaid
graph LR
    subgraph nTask [Sistema nTask]
        Protesto[Protesto Module]
        RCPJ[RCPJ Module]
        Relatorios[Relatorios Module]
        Financeiro[Financeiro Module]
    end
    
    subgraph Externos [Sistemas Externos]
        CRA[CRA<br/>Central de Remessa de Arquivos]
        CENPROT[CENPROT<br/>Central Nacional de Protestos]
        Receita[Receita Federal<br/>Validação CPF/CNPJ]
        TJTO[TJTO<br/>Tribunal de Justiça do Tocantins]
    end
    
    Protesto -->|"Web Service SOAP<br/>+ Arquivos<br/>(Envia/Recebe)"| CRA
    Protesto -->|"API REST<br/>+ Certificado Digital<br/>(Bidirecional)"| CENPROT
    
    RCPJ -->|"Web Service<br/>Consulta CPF/CNPJ<br/>(On-demand)"| Receita
    
    Relatorios -->|"Estatísticas Mensais<br/>Envio de Dados<br/>(Unidirecional)"| TJTO
    
    style Protesto fill:#388e3c,stroke:#fff,stroke-width:2px,color:#fff
    style CRA fill:#f57c00,stroke:#fff,stroke-width:2px,color:#fff
    style CENPROT fill:#f57c00,stroke:#fff,stroke-width:2px,color:#fff
    style TJTO fill:#fbc02d,stroke:#000,stroke-width:2px,color:#000
    style Receita fill:#fbc02d,stroke:#000,stroke-width:2px,color:#000
```

## Fluxos Detalhados

### Fluxo 1: Remessa de Arquivos para CRA

```mermaid
sequenceDiagram
    participant User as Usuário
    participant Protesto as Módulo Protesto
    participant CRA as CRA (SOAP + Arquivos)
    
    User->>Protesto: Solicita remessa de títulos
    Protesto->>Protesto: Prepara dados dos títulos
    Protesto->>Protesto: Gera arquivo (TXT/CSV)
    Protesto->>CRA: Envia metadados via SOAP
    CRA-->>Protesto: Confirma recebimento (SOAP)
    Protesto->>CRA: Transfere arquivo físico (FTP/SFTP)
    CRA->>CRA: Processa arquivo
    CRA-->>Protesto: Retorna status processamento (SOAP)
    alt Sucesso
        Protesto->>Protesto: Atualiza status títulos (remetidos)
    else Erro
        Protesto->>Protesto: Marca títulos com erro
        Protesto->>User: Notifica falha
    end
```

### Fluxo 2: Integração com CENPROT

```mermaid
sequenceDiagram
    participant User as Usuário
    participant Protesto as Módulo Protesto
    participant CENPROT as CENPROT (API REST)
    
    User->>Protesto: Registra/Consulta título
    Protesto->>Protesto: Autentica com certificado digital
    Protesto->>CENPROT: POST/GET /api/v1/protesto (JSON + Certificado)
    CENPROT->>CENPROT: Valida certificado
    CENPROT->>CENPROT: Processa requisição
    alt Certificado Válido
        CENPROT-->>Protesto: 200 OK + Dados JSON
        Protesto->>Protesto: Sincroniza dados localmente
        Protesto->>User: Exibe resultado
    else Certificado Inválido/Expirado
        CENPROT-->>Protesto: 401 Unauthorized
        Protesto->>User: Erro de autenticação
    else Serviço Indisponível
        CENPROT-->>Protesto: 503 Service Unavailable
        Protesto->>Protesto: Retry com backoff
    end
```

### Fluxo 3: Validação com Receita Federal

```mermaid
sequenceDiagram
    participant User as Usuário
    participant RCPJ as Módulo RCPJ
    participant Cache as Cache Local
    participant Receita as Receita Federal (WS)
    
    User->>RCPJ: Cadastra empresa (CNPJ)
    RCPJ->>Cache: Verifica cache de consultas recentes
    alt Cache Hit
        Cache-->>RCPJ: Retorna dados cacheados
        RCPJ->>User: Usa dados do cache
    else Cache Miss
        RCPJ->>Receita: Consulta validação CNPJ (Web Service)
        alt Serviço Disponível
            Receita-->>RCPJ: Retorna dados validados
            RCPJ->>Cache: Armazena no cache (TTL)
            RCPJ->>User: Exibe dados validados
        else Serviço Indisponível
            Receita-->>RCPJ: Timeout/Erro
            RCPJ->>RCPJ: Usa modo degradado
            RCPJ->>User: Exibe dados informados (com ressalva)
        end
    end
```

### Fluxo 4: Envio de Estatísticas para TJTO

```mermaid
sequenceDiagram
    participant Scheduler as Agendador (Cron)
    participant Relatorios as Módulo Relatórios
    participant Modulos as Módulos Operacionais
    participant TJTO as TJTO
    
    Note over Scheduler: Execução Mensal (dia X)
    Scheduler->>Relatorios: Dispara geração relatório mensal
    Relatorios->>Modulos: Agrega dados de todos módulos
    Modulos-->>Relatorios: Retorna dados agregados
    Relatorios->>Relatorios: Formata conforme especificação TJTO
    Relatorios->>TJTO: Envia relatório (Web Service/Arquivo/Portal)
    alt Sucesso
        TJTO-->>Relatorios: Confirma recebimento
        Relatorios->>Relatorios: Registra envio no histórico
    else Falha
        TJTO-->>Relatorios: Erro/Timeout
        Relatorios->>Relatorios: Marca para retry
        Relatorios->>Admin: Alerta de falha no envio
    end
```

## Pontos de Integração e Riscos

### Integrações Críticas (Impacto Diário)
- **CRA**: Se falhar, títulos não são remetidos - paralisia parcial
- **CENPROT**: Se falhar, títulos não são registrados nacionalmente - impacto legal

### Integrações de Alta Importância (Impacto Pontual)
- **Receita Federal**: Se falhar, validações ficam pendentes - pode usar cache/fallback
- **TJTO**: Se falhar no prazo mensal, há risco legal - mas permite retry dentro do mês

## Estratégias de Resiliência

### 1. Circuit Breaker Pattern
- **Para**: CRA, CENPROT, Receita Federal
- **Função**: Prevenir chamadas repetidas quando serviço está indisponível
- **Benefício**: Reduz carga no sistema e melhora tempo de resposta

### 2. Retry com Exponential Backoff
- **Para**: Todas as integrações
- **Função**: Tentar novamente em intervalos crescentes após falha
- **Benefício**: Aumenta chance de sucesso em falhas transitórias

### 3. Queue Assíncrona
- **Para**: CRA (remessa de arquivos), TJTO (estatísticas)
- **Função**: Processar em background sem bloquear usuário
- **Benefício**: Melhor experiência do usuário e resiliência

### 4. Cache Estratégico
- **Para**: Receita Federal (validações), CENPROT (consultas)
- **Função**: Reduzir chamadas externas e funcionar offline temporariamente
- **Benefício**: Performance e resiliência

### 5. Health Checks Proativos
- **Para**: Todas as integrações críticas
- **Função**: Monitorar disponibilidade antes de precisar usar
- **Benefício**: Detecção antecipada de problemas

## Monitoramento Recomendado

### Métricas para Cada Integração
- Taxa de sucesso/falha
- Latência (p50, p95, p99)
- Tempo de resposta do circuito breaker
- Número de retries necessários
- Uso de cache (hit rate)

### Alertas Críticos
- Falha consecutiva em CRA ou CENPROT (> 3 tentativas)
- Certificado CENPROT próximo do vencimento (< 30 dias)
- Falha no envio mensal para TJTO próximo ao prazo
- Taxa de erro > 5% em qualquer integração por mais de 15 minutos
