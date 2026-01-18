# Diagrama de Fluxo de Autenticação e Autorização

Este diagrama ilustra o ciclo de vida da sessão, validação de permissões, uso de middleware e guards no módulo Auth do sistema nTask.

```mermaid
sequenceDiagram
    actor User as Usuário
    participant Frontend as Frontend<br/>(AngularJS)
    participant Backend as Backend<br/>(Laravel/PHP)
    participant AuthModule as Auth Module
    participant Cache as Cache de<br/>Permissões
    participant DB as Database<br/>(MySQL)
    
    Note over User,DB: Fluxo de Login e Autenticação
    User->>Frontend: Acessa URL protegida / Faz login
    Frontend->>Backend: POST /api/v1/auth/login<br/>(Credenciais: usuário, senha)
    activate Backend
    Backend->>AuthModule: Valida credenciais
    activate AuthModule
    AuthModule->>DB: Consulta usuário e senha (hash)
    alt Credenciais Válidas
        DB-->>AuthModule: Retorna dados do usuário
        AuthModule->>DB: Consulta roles e permissões granulares
        DB-->>AuthModule: Retorna permissões (módulo, ação, tipo)
        AuthModule->>Cache: Armazena permissões no cache
        Cache-->>AuthModule: Confirma armazenamento
        AuthModule->>Backend: Gera token/sessão + permissões
        Backend->>Backend: Cria sessão no servidor
        Backend-->>Frontend: Retorna token/cookie de sessão + permissões
        Frontend->>Frontend: Armazena token/cookie
        Frontend-->>User: Redireciona para dashboard
    else Credenciais Inválidas
        DB-->>AuthModule: Usuário não encontrado ou senha incorreta
        AuthModule-->>Backend: Erro de autenticação
        Backend-->>Frontend: 401 Unauthorized
        Frontend-->>User: Exibe erro de login
    end
    deactivate AuthModule
    deactivate Backend
    
    Note over User,DB: Fluxo de Validação de Permissões (Middleware)
    User->>Frontend: Solicita ação (ex: cadastrar título)
    Frontend->>Backend: POST /api/v1/protesto<br/>(Token de sessão no header/cookie)
    activate Backend
    Backend->>AuthModule: Middleware de Auth (intercepta requisição)
    activate AuthModule
    AuthModule->>AuthModule: Extrai token/sessão da requisição
    
    alt Sessão Válida e Ativa
        AuthModule->>Cache: Consulta cache de permissões
        alt Cache Hit
            Cache-->>AuthModule: Retorna permissões do cache
            Note over AuthModule: ⚠️ RISCO: Cache pode estar desatualizado<br/>(Invalidação manual)
        else Cache Miss
            AuthModule->>DB: Consulta permissões no banco
            DB-->>AuthModule: Retorna permissões atualizadas
            AuthModule->>Cache: Atualiza cache (com possível inconsistência)
        end
        
        AuthModule->>AuthModule: Valida permissão específica<br/>(módulo: Protesto, ação: criar, tipo: título)
        alt Permissão Válida
            AuthModule-->>Backend: Permissão concedida (continua requisição)
            Backend->>Backend: Processa requisição (Guards customizados)
            Backend->>DB: Executa operação
            DB-->>Backend: Confirma operação
            Backend->>AuthModule: Registra ação na auditoria
            AuthModule->>DB: Armazena log de auditoria
            Backend-->>Frontend: 200 OK + Resposta
            Frontend-->>User: Ação realizada com sucesso
        else Permissão Negada
            AuthModule-->>Backend: 403 Forbidden
            Backend-->>Frontend: Erro de permissão
            Frontend-->>User: Exibe mensagem de acesso negado
        end
    else Sessão Inválida/Expirada
        AuthModule->>AuthModule: Verifica timeout/inatividade
        AuthModule-->>Backend: 401 Unauthorized (sessão expirada)
        Backend-->>Frontend: Erro de autenticação
        Frontend->>Frontend: Limpa token/cookie
        Frontend-->>User: Redireciona para login
    end
    deactivate AuthModule
    deactivate Backend
    
    Note over User,DB: Bloqueio por Inatividade
    User->>User: Fica inativo (timeout configurável)
    Backend->>AuthModule: Detecta inatividade (cron job ou verificação)
    AuthModule->>DB: Atualiza status da sessão (bloqueada)
    AuthModule->>Cache: Invalida cache de permissões dessa sessão
    Note over Cache: ⚠️ Invalidação MANUAL - pode causar inconsistências<br/>se não for executada corretamente
    
    Note over User,DB: Logout
    User->>Frontend: Solicita logout
    Frontend->>Backend: POST /api/v1/auth/logout<br/>(Token no header)
    Backend->>AuthModule: Processa logout
    AuthModule->>DB: Invalida sessão
    AuthModule->>Cache: Remove permissões do cache
    AuthModule->>DB: Registra logout na auditoria
    Backend-->>Frontend: Confirma logout
    Frontend->>Frontend: Limpa token/cookie
    Frontend-->>User: Redireciona para login
```

## Componentes do Fluxo de Autenticação

### 1. Inicialização de Sessão (Login)
- **Entrada**: Credenciais (usuário, senha)
- **Processo**: 
  - Validação de credenciais no banco
  - Consulta de roles e permissões granulares
  - Armazenamento de permissões no cache (com risco de inconsistência)
  - Geração de token/sessão
- **Saída**: Token/cookie de sessão + permissões para o frontend

### 2. Middleware de Autenticação
- **Função**: Interceptar todas as requisições a rotas protegidas
- **Processo**:
  - Extração de token/sessão da requisição
  - Validação de sessão (ativa, não expirada)
  - Consulta de permissões (cache ou banco)
  - Validação de permissão específica para a ação

### 3. Guards Customizados
- **Contextos**: `web`, `API`, `interno`
- **Função**: Aplicar lógicas diferentes de autenticação/autorização conforme o contexto
- **Exemplo**: 
  - `web`: Sessão tradicional com cookies
  - `API`: Token no header
  - `interno`: Validação simplificada para comunicação entre módulos

### 4. Cache de Permissões
- **Problema Crítico**: Invalidação manual pode causar inconsistências
- **Cenário de Risco**: 
  - Permissões alteradas no banco
  - Cache não é invalidado automaticamente
  - Usuário mantém permissões antigas até logout ou invalidação manual
- **Impacto**: Usuário pode ter acesso negado ou concedido incorretamente

### 5. Auditoria
- **Registros**: Login, logout, ações críticas
- **Armazenamento**: Banco de dados MySQL
- **Consulta**: Via `/api/v1/auth/auditoria` (requer permissão de auditor)

## Pontos Críticos de Segurança Identificados

### 1. Cache de Permissões com Invalidação Manual ⚠️
- **Risco**: ALTO - Permissões podem estar desatualizadas
- **Impacto**: Usuário pode realizar ações não autorizadas ou ter acesso negado incorretamente
- **Solução Recomendada**: TTL automático ou invalidação baseada em eventos

### 2. Baseado em Sessão (Não JWT)
- **Característica**: Sessões no servidor, não stateless
- **Impacto**: Requer armazenamento de sessão (memória/banco), não é escalável horizontalmente
- **Vantagem**: Permite invalidar sessão imediatamente (útil para bloqueio)

### 3. Múltiplos Guards Customizados
- **Complexidade**: Diferentes lógicas para diferentes contextos
- **Risco**: Inconsistências entre guards podem abrir vulnerabilidades
- **Recomendação**: Documentação clara e testes de cada guard

### 4. Timeout Configurável
- **Característica**: Sessões expiram após período de inatividade
- **Risco**: Configuração muito longa = risco de segurança, muito curta = má UX
- **Recomendação**: Balanceamento adequado e possível "keep-alive" para usuários ativos

## Níveis de Usuário (Roles)

### Admin
- **Permissões**: Acesso total a todos os módulos e ações
- **Uso**: Gestores e administradores do sistema

### Operador
- **Permissões**: Acesso a módulos operacionais com ações limitadas
- **Uso**: Funcionários que executam operações diárias

### Consulta
- **Permissões**: Apenas leitura em módulos específicos
- **Uso**: Usuários que precisam consultar informações sem modificar

### Auditor
- **Permissões**: Acesso a logs, relatórios de auditoria e consultas
- **Uso**: Auditores que verificam conformidade e rastreabilidade

## Permissões Granulares

### Estrutura
- **Módulo**: Protesto, RTD, RCPJ, CP, Financeiro, etc.
- **Ação**: criar, ler, atualizar, deletar, aprovar, cancelar
- **Tipo de Registro**: título, protocolo, empresa, processo, etc.

### Exemplos
- `Protesto:criar:título` - Permite criar títulos no módulo de Protesto
- `Financeiro:ler:movimentação` - Permite consultar movimentações financeiras
- `RCPJ:atualizar:empresa` - Permite alterar dados de empresas

## Recomendações para Modernização do Auth

### Prioridade ALTA
1. **Implementar TTL automático no cache de permissões** - Eliminar risco de inconsistência
2. **Implementar invalidação baseada em eventos** - Quando permissões mudam, invalidar cache automaticamente
3. **Adicionar testes de segurança** - Validar que guards funcionam corretamente

### Prioridade MÉDIA
1. **Considerar migração para JWT** - Para melhor escalabilidade (após estabilizar cache)
2. **Implementar MFA (Multi-Factor Authentication)** - Aumentar segurança
3. **Melhorar logging de auditoria** - Mais detalhes sobre tentativas de acesso negado

### Prioridade BAIXA
1. **Documentar lógica de cada guard** - Para facilitar manutenção futura
2. **Implementar rate limiting** - Prevenir brute force attacks
3. **Adicionar sessões por dispositivo** - Melhor rastreabilidade
