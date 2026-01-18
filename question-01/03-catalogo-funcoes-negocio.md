# Catálogo de Funções de Negócio por Módulo

Este documento lista as principais funcionalidades de negócio de cada módulo do sistema nTask, servindo como base para identificar a lógica de negócio encapsulada.

## 1. Módulo: Protesto

### Funções Principais
- **Distribuição de Títulos**: Atribuição e organização de títulos protestados para processamento
- **Intimação**: Gestão do processo de intimação dos devedores sobre títulos em protesto
- **Pagamento**: Processamento de pagamentos de títulos protestados
- **Cancelamento**: Gestão do cancelamento de protestos após quitação ou outros motivos legais
- **Integração CRA**: Remessa de arquivos para Central de Remessa de Arquivos
- **Integração CENPROT**: Gestão de protestos através da Central Nacional de Protestos

### Responsabilidades Críticas
- Manter rastreabilidade completa do ciclo de vida de cada título
- Garantir conformidade legal com processos de protesto
- Sincronizar dados com sistemas externos (CRA, CENPROT)

### Integrações
- **Financeiro**: Gera movimentações financeiras a partir de pagamentos
- **CP**: Pode originar processos internos de controle

---

## 2. Módulo: RTD (Registro de Títulos e Documentos)

### Funções Principais
- **Gestão de Protocolos**: Controle e numeração de protocolos de registro
- **Livros de Registro**: Manutenção e controle de livros oficiais
- **Índices**: Geração e manutenção de índices para busca e consulta
- **Certidões**: Emissão de certidões de registro conforme solicitação

### Responsabilidades Críticas
- Garantir integridade e sequência dos protocolos
- Manter conformidade com legislação de registros
- Assegurar rastreabilidade histórica completa

### Integrações
- **CP**: Pode ser origem de processos de controle interno

---

## 3. Módulo: RCPJ (Registro Civil de Pessoas Jurídicas)

### Funções Principais
- **Cadastro de Empresas**: Registro inicial de pessoas jurídicas
- **Alterações Contratuais**: Processamento de alterações em contratos sociais e atos constitutivos
- **Certidões**: Emissão de certidões de empresas registradas
- **Validação Receita Federal**: Consulta e validação de dados empresariais

### Responsabilidades Críticas
- Manter dados atualizados e sincronizados com Receita Federal
- Garantir conformidade legal com registros empresariais
- Assegurar histórico completo de alterações

### Integrações
- **Receita Federal**: Validação de CPF/CNPJ e dados empresariais
- **CP**: Pode ser origem de processos de controle interno

---

## 4. Módulo: CP (Controle de Processos)

### Funções Principais
- **Workflow de Tarefas**: Gestão de fluxos de trabalho e distribuição de tarefas
- **Acompanhamento de Prazos**: Controle e alertas de prazos legais e internos
- **Distribuição de Trabalho**: Atribuição de processos e tarefas a operadores
- **Originação de Processos**: Criação de processos que podem originar em módulos operacionais

### Responsabilidades Críticas
- Garantir que todos os prazos sejam respeitados
- Manter distribuição equilibrada de carga de trabalho
- Rastrear todo o ciclo de vida de processos internos

### Integrações
- **Protesto**: Pode originar processos relacionados a títulos
- **RTD**: Pode originar processos de registro
- **RCPJ**: Pode originar processos de registro empresarial

---

## 5. Módulo: Financeiro

### Funções Principais
- **Gestão de Caixa**: Controle de entradas e saídas de valores
- **Emolumentos**: Cálculo e registro de emolumentos de serviços prestados
- **Repasses**: Gestão de repasses obrigatórios para órgãos públicos
- **Conciliação Bancária**: Conferência e reconciliação de movimentações bancárias
- **Relatórios de Prestação de Contas**: Geração de relatórios para prestação de contas

### Responsabilidades Críticas
- Garantir exatidão de todos os cálculos financeiros
- Manter conciliação precisa com extratos bancários
- Assegurar conformidade com obrigações de repasse

### Integrações
- **Protesto**: Recebe movimentações financeiras geradas por pagamentos

---

## 6. Módulo: Auth (Autenticação)

### Funções Principais
- **Autenticação de Usuários**: Login e validação de credenciais
- **Controle de Sessões**: Gerenciamento de sessões ativas e timeouts
- **Permissões Granulares**: Controle detalhado de permissões por módulo, ação e tipo de registro
- **Roles e Níveis**: Gerenciamento de perfis (admin, operador, consulta, auditor)
- **Auditoria de Acessos**: Registro completo de login/logout e ações críticas
- **Guards Customizados**: Diferentes lógicas de autenticação por contexto (web, API, interno)

### Responsabilidades Críticas
- Garantir segurança total do sistema
- Manter controle granular de acesso
- Assegurar rastreabilidade completa de ações

### Observações Críticas
- Cache de permissões com invalidação manual pode causar inconsistências
- Middleware presente em todas as rotas protegidas
- Base para todos os outros módulos

---

## 7. Módulo: Relatórios

### Funções Principais
- **Relatórios Gerenciais**: Análises e métricas para gestão do cartório
- **Relatórios Estatísticos**: Estatísticas operacionais e de performance
- **Relatórios Regulatórios**: Relatórios obrigatórios para órgãos reguladores
- **Exportação Múltiplos Formatos**: Geração de relatórios em diversos formatos (PDF, Excel, CSV, etc.)
- **Geração Assíncrona**: Processamento em background para relatórios complexos

### Responsabilidades Críticas
- Agregar dados de múltiplas fontes (todos os módulos)
- Garantir precisão e completude dos dados
- Assegurar performance mesmo com grandes volumes de dados

### Integrações
- **Todos os Módulos**: Consome dados de Protesto, RTD, RCPJ, CP, Financeiro e Auth

---

## Análise Transversal

### Fluxos de Negócio Críticos Identificados
1. **Fluxo de Protesto Completo**: Distribuição → Intimação → Pagamento → Registro Financeiro
2. **Fluxo de Registro**: Protocolo → Livro → Índice → Certidão
3. **Fluxo de Processo Interno**: Origem (CP) → Execução (Módulo Operacional) → Finalização
4. **Fluxo de Autenticação**: Login → Validação → Permissões → Acesso Controlado

### Pontos de Atenção para Modernização
- Módulos com lógica de negócio complexa embutida (especialmente Protesto e Financeiro)
- Dependências síncronas que podem causar bloqueios (Protesto → Financeiro)
- Relatórios que dependem de múltiplos módulos podem sofrer com mudanças de schema
