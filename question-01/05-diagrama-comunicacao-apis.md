# Diagrama de Comunicação de Módulos via APIs

Este diagrama ilustra como os módulos do sistema nTask se comunicam através das APIs REST internas.

```mermaid
graph LR
    subgraph Frontend [Frontend AngularJS]
        UI[Interface de Usuário]
    end
    
    subgraph APIs [APIs REST Internas]
        API_Auth["/api/v1/auth/*"]
        API_Protesto["/api/v1/protesto/*"]
        API_Financeiro["/api/v1/financeiro/*"]
        API_Relatorios["/api/v1/relatorios/*"]
    end
    
    subgraph Modules [Módulos Backend]
        Auth[Auth Module]
        Protesto[Protesto Module]
        Financeiro[Financeiro Module]
        Relatorios[Relatorios Module]
        CP[CP Module]
        RTD[RTD Module]
        RCPJ[RCPJ Module]
    end
    
    UI -->|"Requisições HTTP"| API_Auth
    UI -->|"Requisições HTTP"| API_Protesto
    UI -->|"Requisições HTTP"| API_Financeiro
    UI -->|"Requisições HTTP"| API_Relatorios
    
    API_Auth -->|"Validação"| Auth
    API_Protesto -->|"Processamento"| Protesto
    API_Financeiro -->|"Processamento"| Financeiro
    API_Relatorios -->|"Geração Assíncrona"| Relatorios
    
    Auth -->|"/api/v1/auth/*<br/>(Validação)"| Protesto
    Auth -->|"/api/v1/auth/*<br/>(Validação)"| Financeiro
    Auth -->|"/api/v1/auth/*<br/>(Validação)"| Relatorios
    
    Protesto -->|"Gera Movimentação"| Financeiro
    Financeiro -->|"Consulta Movimentações"| Protesto
    
    Relatorios -->|"Agrega Dados"| Protesto
    Relatorios -->|"Agrega Dados"| Financeiro
    Relatorios -->|"Agrega Dados"| RTD
    Relatorios -->|"Agrega Dados"| RCPJ
    Relatorios -->|"Agrega Dados"| CP
    
    CP -->|"Consulta Processos"| Protesto
    CP -->|"Consulta Processos"| RTD
    CP -->|"Consulta Processos"| RCPJ
    
    style API_Auth fill:#d32f2f,stroke:#fff,stroke-width:2px,color:#fff
    style Auth fill:#d32f2f,stroke:#fff,stroke-width:2px,color:#fff
    style API_Relatorios fill:#1976d2,stroke:#fff,stroke-width:2px,color:#fff
    style Relatorios fill:#1976d2,stroke:#fff,stroke-width:2px,color:#fff
```

## Fluxos de Comunicação

### Fluxo 1: Autenticação e Autorização
```
Frontend → /api/v1/auth/login → Auth Module
Auth Module → Valida credenciais → Retorna token/sessão
Todos os módulos → /api/v1/auth/validar-permissao → Auth Module (via middleware)
```

### Fluxo 2: Operação de Protesto com Impacto Financeiro
```
Frontend → /api/v1/protesto/{id}/pagamento → Protesto Module
Protesto Module → Processa pagamento → Gera movimentação financeira
Protesto Module → [Comunicação Interna] → Financeiro Module (registra movimentação)
```

### Fluxo 3: Geração de Relatório
```
Frontend → /api/v1/relatorios/solicitar → Relatórios Module
Relatórios Module → Agrega dados de múltiplos módulos:
  - Consulta Protesto Module
  - Consulta Financeiro Module
  - Consulta RTD Module
  - Consulta RCPJ Module
  - Consulta CP Module
Relatórios Module → Gera relatório assíncrono → Retorna jobId
Frontend → /api/v1/relatorios/{jobId}/status → Polling de status
```

### Fluxo 4: Consulta de Processo pelo CP
```
Frontend → /api/v1/protesto/* → CP Module (via frontend)
CP Module → Consulta Protesto Module (para processos relacionados)
CP Module → Retorna dados agregados
```

## Padrões de Comunicação Identificados

### 1. Autenticação Centralizada
- **Padrão**: Todos os módulos validam permissões via Auth
- **Implementação Provável**: Middleware global que intercepta requisições
- **Risco**: Auth é ponto único de falha

### 2. Comunicação Síncrona
- **Padrão**: Chamadas HTTP diretas entre módulos
- **Exemplo**: Protesto → Financeiro
- **Risco**: Bloqueio se módulo destino estiver lento/indisponível

### 3. Comunicação Assíncrona (Relatórios)
- **Padrão**: Job queue para processamento pesado
- **Benefício**: Não bloqueia requisições do usuário
- **Implementação Provável**: Queue worker pattern

### 4. Agregação de Dados (Relatórios)
- **Padrão**: Relatórios consulta múltiplos módulos
- **Risco**: Performance pode degradar com muitos módulos
- **Oportunidade**: Cache ou materialização de views

## Pontos Críticos de Acoplamento

### Acoplamento Forte
1. **Auth → Todos**: Dependência crítica única
2. **Protesto ↔ Financeiro**: Comunicação bidirecional síncrona

### Acoplamento Médio
1. **Relatórios → Múltiplos**: Consultas para agregação
2. **CP → Módulos Operacionais**: Consultas para coordenação

## Recomendações para Modernização

### Curto Prazo
- Isolar chamadas internas com circuit breakers
- Implementar retry logic para comunicações críticas
- Adicionar logging detalhado em todas as chamadas entre módulos

### Médio Prazo
- Considerar message queue para Protesto → Financeiro (desacoplar)
- Implementar cache de permissões com TTL automático (reduzir dependência de Auth)
- Criar API gateway para gerenciar rate limiting e segurança

### Longo Prazo
- Avaliar migração para event-driven architecture
- Considerar separação de bounded contexts (microserviços futuros)
- Implementar service mesh para observabilidade avançada
