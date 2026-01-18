# Catálogo de APIs Internas

Este documento descreve cada API REST interna do sistema nTask, sua função, módulos consumidores/provedores prováveis e hipóteses iniciais sobre seus contratos.

## API: /api/v1/protesto/*

### Função
Consulta e operações relacionadas ao ciclo de vida de títulos protestados.

### Módulos Prováveis
- **Provedor**: Módulo Protesto
- **Consumidores Prováveis**: 
  - Frontend (AngularJS) para interface de usuário
  - Módulo CP para consultas de processos relacionados
  - Módulo Relatórios para agregação de dados
  - Módulo Financeiro para consulta de títulos pagos

### Operações Implícitas (Hipóteses)

#### GET /api/v1/protesto
- **Descrição**: Listagem de títulos protestados com filtros
- **Parâmetros Esperados**: filtros (status, data, devedor), paginação
- **Resposta**: Array de títulos com dados principais

#### GET /api/v1/protesto/{id}
- **Descrição**: Consulta de detalhes de um título específico
- **Parâmetros**: ID do título
- **Resposta**: Objeto completo com histórico e movimentações

#### POST /api/v1/protesto
- **Descrição**: Criação/registro de novo título para protesto
- **Body Esperado**: Dados do título (valor, devedor, vencimento, etc.)
- **Resposta**: Título criado com ID gerado

#### PUT /api/v1/protesto/{id}
- **Descrição**: Atualização de dados de título (ex.: status, intimações)
- **Body Esperado**: Campos a serem atualizados
- **Resposta**: Título atualizado

#### POST /api/v1/protesto/{id}/pagamento
- **Descrição**: Registro de pagamento de título
- **Body Esperado**: Dados do pagamento (valor, data, forma)
- **Resposta**: Confirmação e geração de movimentação financeira

#### POST /api/v1/protesto/{id}/cancelamento
- **Descrição**: Cancelamento de protesto
- **Body Esperado**: Motivo do cancelamento
- **Resposta**: Confirmação de cancelamento

### Formatos de Dados (Hipóteses)
- **Request/Response**: JSON
- **Autenticação**: Provavelmente via token/sessão no header
- **Validação**: Middleware de validação de entrada

---

## API: /api/v1/financeiro/*

### Função
Gestão de movimentações e saldos financeiros do cartório.

### Módulos Prováveis
- **Provedor**: Módulo Financeiro
- **Consumidores Prováveis**:
  - Frontend para dashboards financeiros
  - Módulo Protesto para consulta de movimentações geradas
  - Módulo Relatórios para relatórios financeiros
  - Módulo CP para consultas de processos com impacto financeiro

### Operações Implícitas (Hipóteses)

#### GET /api/v1/financeiro/caixa
- **Descrição**: Consulta de saldo de caixa
- **Parâmetros**: Período, tipo de movimentação
- **Resposta**: Saldo atual e movimentações

#### GET /api/v1/financeiro/emolumentos
- **Descrição**: Consulta de emolumentos calculados
- **Parâmetros**: Período, serviço, filtros
- **Resposta**: Lista de emolumentos com valores

#### GET /api/v1/financeiro/repasses
- **Descrição**: Consulta de repasses programados/realizados
- **Parâmetros**: Período, status
- **Resposta**: Lista de repasses

#### POST /api/v1/financeiro/concilacao
- **Descrição**: Iniciar processo de conciliação bancária
- **Body Esperado**: Dados do extrato bancário
- **Resposta**: Resultado da conciliação

#### GET /api/v1/financeiro/movimentacoes
- **Descrição**: Listagem de movimentações financeiras
- **Parâmetros**: Filtros (origem, tipo, período), paginação
- **Resposta**: Array de movimentações

#### GET /api/v1/financeiro/relatorios/prestacao-contas
- **Descrição**: Geração de relatório de prestação de contas
- **Parâmetros**: Período, formato
- **Resposta**: Dados do relatório ou link para download

### Formatos de Dados (Hipóteses)
- **Request/Response**: JSON
- **Valores Monetários**: Provavelmente em centavos (inteiro) ou formato decimal fixo
- **Autenticação**: Requer permissões específicas (admin/financeiro)

---

## API: /api/v1/relatorios/*

### Função
Geração assíncrona de relatórios gerenciais, estatísticos e regulatórios.

### Módulos Prováveis
- **Provedor**: Módulo Relatórios
- **Consumidores Prováveis**:
  - Frontend para solicitação de relatórios
  - Módulo CP para relatórios de processos
  - Usuários administrativos para relatórios gerenciais
  - Integração com TJTO para estatísticas mensais

### Operações Implícitas (Hipóteses)

#### POST /api/v1/relatorios/solicitar
- **Descrição**: Solicitar geração de relatório
- **Body Esperado**: Tipo de relatório, parâmetros, período, formato
- **Resposta**: ID da requisição (job assíncrono)

#### GET /api/v1/relatorios/{jobId}/status
- **Descrição**: Consultar status de geração de relatório
- **Parâmetros**: ID do job
- **Resposta**: Status (pendente, processando, concluído, erro), progresso

#### GET /api/v1/relatorios/{jobId}/download
- **Descrição**: Download do relatório gerado
- **Parâmetros**: ID do job
- **Resposta**: Arquivo (PDF, Excel, CSV) ou link temporário

#### GET /api/v1/relatorios/tipos
- **Descrição**: Listar tipos de relatórios disponíveis
- **Resposta**: Array com tipos e parâmetros aceitos

### Formatos de Dados (Hipóteses)
- **Geração Assíncrona**: Provavelmente usa queue/worker pattern
- **Formatos de Saída**: PDF, Excel, CSV, JSON
- **Notificações**: Possível webhook ou polling para status

---

## API: /api/v1/auth/*

### Função
Validação de tokens, permissões de acesso e operações de autenticação.

### Módulos Prováveis
- **Provedor**: Módulo Auth
- **Consumidores Prováveis**:
  - Todos os outros módulos (via middleware)
  - Frontend para validação de sessão
  - APIs internas para validação de permissões
  - Outros sistemas que se integram ao nTask

### Operações Implícitas (Hipóteses)

#### POST /api/v1/auth/login
- **Descrição**: Autenticação de usuário
- **Body Esperado**: Credenciais (usuário, senha)
- **Resposta**: Token de sessão, dados do usuário, permissões

#### POST /api/v1/auth/logout
- **Descrição**: Encerramento de sessão
- **Headers**: Token de autenticação
- **Resposta**: Confirmação de logout

#### GET /api/v1/auth/perfil
- **Descrição**: Consulta de perfil e permissões do usuário autenticado
- **Headers**: Token de autenticação
- **Resposta**: Dados do perfil, roles, permissões granulares

#### POST /api/v1/auth/validar-token
- **Descrição**: Validação de token/sessão (usado internamente por outros módulos)
- **Body Esperado**: Token
- **Resposta**: Validação (válido/inválido), dados do usuário se válido

#### POST /api/v1/auth/validar-permissao
- **Descrição**: Validação de permissão específica (usado internamente)
- **Body Esperado**: Token, módulo, ação, tipo de registro
- **Resposta**: Autorizado/Não autorizado

#### GET /api/v1/auth/auditoria
- **Descrição**: Consulta de logs de auditoria
- **Parâmetros**: Filtros (usuário, período, ação), paginação
- **Resposta**: Lista de eventos de auditoria
- **Permissões**: Requer role de auditor ou admin

### Formatos de Dados (Hipóteses)
- **Autenticação Baseada em Sessão**: Provavelmente cookie-based ou token no header
- **Cache de Permissões**: Permissões podem ser retornadas do cache (risco de inconsistência)
- **Guards Customizados**: Diferentes validações para web, API, interno

---

## Análise de Contratos e Dependências

### Padrões Identificados
1. **Estrutura RESTful**: Endpoints seguem convenções REST
2. **Versionamento**: APIs versionadas (v1) indicando planejamento para evolução
3. **Autenticação Centralizada**: Todas as APIs dependem do módulo Auth
4. **Assíncrono para Relatórios**: Geração de relatórios não bloqueia requisições

### Pontos de Atenção
1. **Acoplamento via API**: Módulos se comunicam via HTTP mesmo sendo internos (pode indicar arquitetura preparada para futura separação)
2. **Protesto → Financeiro**: Comunicação provavelmente síncrona, pode causar bloqueios
3. **Auth → Todos**: Dependência crítica única - qualquer falha impacta tudo

### Hipóteses para Validação (quando houver acesso ao código)
- Consistência dos contratos entre documentação e implementação
- Tratamento de erros padronizado
- Rate limiting e proteções de segurança
- Performance e latência das chamadas internas
- Uso de cache em chamadas frequentes
