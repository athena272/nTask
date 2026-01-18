# Catálogo de Roles e Permissões

Este documento descreve os níveis de usuário (roles), as permissões granulares por módulo/ação/registro, e o funcionamento do cache de permissões no sistema nTask.

## Níveis de Usuário (Roles)

### 1. Admin (Administrador)

#### Descrição
Usuário com acesso total e irrestrito ao sistema, capaz de gerenciar configurações, usuários e todos os módulos operacionais.

#### Permissões Gerais
- **Acesso Total**: Todos os módulos sem restrições
- **Gerenciamento de Usuários**: Criar, editar, deletar usuários
- **Gestão de Permissões**: Atribuir e modificar roles e permissões
- **Configurações do Sistema**: Alterar parâmetros globais
- **Acesso a Logs e Auditoria**: Visualização completa de logs do sistema

#### Permissões por Módulo

##### Protesto
- Criar, ler, atualizar, deletar títulos
- Aprovar cancelamentos e alterações
- Gerenciar integrações com CRA e CENPROT
- Visualizar e exportar relatórios completos

##### RTD (Registro de Títulos e Documentos)
- Criar, ler, atualizar protocolos
- Gerenciar livros e índices
- Emitir e cancelar certidões
- Acessar histórico completo de registros

##### RCPJ (Registro Civil de Pessoas Jurídicas)
- Criar, ler, atualizar cadastros de empresas
- Processar alterações contratuais
- Emitir certidões empresariais
- Validar dados com Receita Federal

##### CP (Controle de Processos)
- Criar, atribuir e gerenciar processos
- Modificar prazos e workflows
- Reatribuir tarefas entre operadores
- Visualizar métricas e dashboards gerenciais

##### Financeiro
- Acessar caixa e movimentações
- Gerenciar emolumentos e repasses
- Executar conciliação bancária
- Gerar e aprovar relatórios de prestação de contas

##### Relatórios
- Gerar todos os tipos de relatórios
- Acessar relatórios históricos
- Configurar templates de relatórios
- Agendar gerações automáticas

##### Auth
- Gerenciar usuários, roles e permissões
- Configurar timeout de sessões
- Invalidar sessões e caches manualmente
- Acessar logs completos de auditoria

---

### 2. Operador

#### Descrição
Usuário que executa operações diárias nos módulos operacionais, sem acesso a configurações administrativas ou relatórios gerenciais sensíveis.

#### Permissões Gerais
- **Acesso Operacional**: Módulos operacionais com ações específicas
- **Sem Gerenciamento de Usuários**: Não pode criar ou modificar usuários
- **Sem Configurações Globais**: Não acessa configurações do sistema
- **Acesso Limitado a Logs**: Apenas logs de suas próprias ações

#### Permissões por Módulo

##### Protesto
- Criar novos títulos para protesto
- Registrar intimações e atualizar status
- Processar pagamentos de títulos
- Consultar títulos e histórico
- **Restrições**: Não pode aprovar cancelamentos de alto valor, não acessa integrações diretas

##### RTD
- Criar e atualizar protocolos
- Registrar documentos nos livros
- Atualizar índices
- Emitir certidões (algumas restrições por tipo)
- **Restrições**: Não pode modificar livros fechados, não pode cancelar certidões emitidas

##### RCPJ
- Cadastrar novas empresas
- Registrar alterações contratuais
- Validar dados com Receita Federal
- Emitir certidões básicas
- **Restrições**: Alterações estruturais podem requerer aprovação

##### CP
- Criar processos internos
- Atribuir tarefas a si mesmo
- Atualizar status de processos
- Visualizar processos atribuídos
- **Restrições**: Não pode reatribuir tarefas de outros, não acessa métricas gerenciais

##### Financeiro
- Registrar movimentações de caixa
- Calcular emolumentos
- Consultar saldos e extratos
- **Restrições**: Não pode executar conciliação bancária, não aprova repasses, não gera relatórios de prestação de contas

##### Relatórios
- Gerar relatórios operacionais básicos
- Exportar relatórios de suas próprias operações
- **Restrições**: Não acessa relatórios gerenciais ou estatísticos sensíveis

##### Auth
- Visualizar seu próprio perfil
- Alterar sua própria senha
- **Restrições**: Não acessa gestão de usuários ou permissões

---

### 3. Consulta

#### Descrição
Usuário com acesso somente de leitura para consultas e emissão de certidões, sem permissão para criar ou modificar registros.

#### Permissões Gerais
- **Somente Leitura**: Consulta de dados sem modificação
- **Emissão de Certidões**: Pode emitir certidões conforme permissões
- **Sem Operações**: Não pode criar, atualizar ou deletar registros
- **Acesso Limitado**: Apenas módulos específicos conforme necessidade

#### Permissões por Módulo

##### Protesto
- Consultar títulos e histórico
- Visualizar status de intimações e pagamentos
- **Restrições**: Sem criação ou modificação, sem acesso a dados financeiros detalhados

##### RTD
- Consultar protocolos e registros
- Emitir certidões de registro
- Consultar índices para busca
- **Restrições**: Sem criação de protocolos, sem modificação de livros

##### RCPJ
- Consultar cadastros de empresas
- Emitir certidões empresariais
- Validar CPF/CNPJ (consulta)
- **Restrições**: Sem cadastro ou alteração de empresas

##### CP
- Consultar processos (limitado)
- Visualizar tarefas atribuídas (se aplicável)
- **Restrições**: Sem criação ou atribuição de processos

##### Financeiro
- Consultar movimentações (limitado)
- Visualizar emolumentos calculados
- **Restrições**: Sem acesso a valores detalhados, sem modificações

##### Relatórios
- Gerar relatórios de consulta básicos
- Exportar dados de consultas realizadas
- **Restrições**: Relatórios limitados, sem dados sensíveis

##### Auth
- Visualizar seu próprio perfil
- **Restrições**: Sem alterações de senha (conforme política)

---

### 4. Auditor

#### Descrição
Usuário especializado em consultar logs, relatórios de auditoria e rastreabilidade de ações, sem acesso a operações modificadoras.

#### Permissões Gerais
- **Foco em Auditoria**: Acesso privilegiado a logs e rastreabilidade
- **Consulta Avançada**: Relatórios e consultas detalhadas
- **Sem Operações Modificadoras**: Não pode criar, atualizar ou deletar
- **Acesso Transversal**: Consulta dados de todos os módulos para auditoria

#### Permissões por Módulo

##### Protesto
- Consultar histórico completo de títulos
- Visualizar log de todas as operações
- Consultar integrações com CRA/CENPROT
- Exportar relatórios de auditoria

##### RTD
- Consultar histórico completo de protocolos
- Visualizar logs de alterações em livros
- Consultar emissão de certidões
- Acessar rastreabilidade de registros

##### RCPJ
- Consultar histórico completo de cadastros
- Visualizar alterações contratuais com timestamp
- Consultar validações com Receita Federal
- Rastrear mudanças em dados empresariais

##### CP
- Consultar histórico completo de processos
- Visualizar atribuições e reatribuições
- Consultar métricas e prazos
- Rastrear fluxo de processos

##### Financeiro
- Consultar todas as movimentações financeiras
- Visualizar conciliações e ajustes
- Consultar emolumentos e repasses
- Rastrear mudanças em valores e cálculos

##### Relatórios
- Gerar relatórios de auditoria completos
- Consultar histórico de gerações
- Acessar relatórios estatísticos e gerenciais
- Exportar dados para análise externa

##### Auth
- **Acesso Privilegiado**: Acesso completo a logs de auditoria
- Consultar histórico de logins/logouts
- Visualizar tentativas de acesso negado
- Consultar alterações de permissões
- Rastrear uso de sessões e tokens
- **Função Principal**: Monitoramento de segurança e conformidade

---

## Permissões Granulares: Estrutura e Exemplos

### Estrutura de Permissão
As permissões seguem o padrão: **Módulo:Ação:TipoRegistro**

#### Componentes
- **Módulo**: Identifica o módulo afetado (Protesto, RTD, RCPJ, CP, Financeiro, Relatórios, Auth)
- **Ação**: Define a operação permitida (criar, ler, atualizar, deletar, aprovar, cancelar, emitir)
- **Tipo de Registro**: Especifica o tipo de dado (título, protocolo, empresa, processo, movimentação, relatório, usuário)

### Exemplos de Permissões

#### Módulo Protesto
- `Protesto:criar:título` - Criar novos títulos
- `Protesto:ler:título` - Consultar títulos
- `Protesto:atualizar:título` - Atualizar dados de títulos
- `Protesto:aprovacao:cancelamento` - Aprovar cancelamentos
- `Protesto:integração:CRA` - Acessar configurações de integração CRA
- `Protesto:integração:CENPROT` - Acessar configurações de integração CENPROT

#### Módulo RTD
- `RTD:criar:protocolo` - Criar protocolos
- `RTD:ler:protocolo` - Consultar protocolos
- `RTD:atualizar:índice` - Atualizar índices
- `RTD:emitir:certidão` - Emitir certidões
- `RTD:atualizar:livro` - Atualizar livros de registro

#### Módulo RCPJ
- `RCPJ:criar:empresa` - Cadastrar empresas
- `RCPJ:ler:empresa` - Consultar empresas
- `RCPJ:atualizar:empresa` - Alterar dados de empresas
- `RCPJ:validar:CNPJ` - Executar validação com Receita Federal
- `RCPJ:emitir:certidão` - Emitir certidões empresariais

#### Módulo CP
- `CP:criar:processo` - Criar processos internos
- `CP:ler:processo` - Consultar processos
- `CP:atribuir:tarefa` - Atribuir tarefas
- `CP:atualizar:prazo` - Modificar prazos
- `CP:ler:métricas` - Visualizar métricas gerenciais

#### Módulo Financeiro
- `Financeiro:criar:movimentação` - Registrar movimentações
- `Financeiro:ler:caixa` - Consultar saldo de caixa
- `Financeiro:calcular:emolumento` - Calcular emolumentos
- `Financeiro:aprovar:repasse` - Aprovar repasses
- `Financeiro:executar:conciliação` - Executar conciliação bancária
- `Financeiro:gerar:relatório` - Gerar relatórios financeiros

#### Módulo Relatórios
- `Relatórios:gerar:gerencial` - Gerar relatórios gerenciais
- `Relatórios:gerar:estatístico` - Gerar relatórios estatísticos
- `Relatórios:gerar:regulatório` - Gerar relatórios regulatórios
- `Relatórios:agendar:automático` - Configurar gerações automáticas

#### Módulo Auth
- `Auth:criar:usuário` - Criar novos usuários
- `Auth:atualizar:usuário` - Modificar usuários
- `Auth:atribuir:permissão` - Atribuir permissões
- `Auth:ler:auditoria` - Consultar logs de auditoria
- `Auth:invalidar:sessão` - Invalidar sessões manualmente
- `Auth:configurar:timeout` - Configurar timeout de sessões

---

## Funcionamento do Cache de Permissões

### Arquitetura do Cache
- **Armazenamento**: Cache em memória (provavelmente Redis ou memória do PHP)
- **Chave**: Baseada em ID do usuário + sessão
- **Valor**: Array/JSON com todas as permissões do usuário
- **TTL**: Não especificado (possível cache permanente até invalidação)

### Fluxo de Cache

#### 1. Primeira Consulta (Cache Miss)
```
Login → Consulta permissões no banco → Armazena no cache → Retorna permissões
```

#### 2. Consultas Subsequentes (Cache Hit)
```
Requisição → Middleware consulta cache → Retorna permissões do cache (rápido)
```

#### 3. Invalidação Manual (Problema Crítico)
```
Admin altera permissões no banco → Admin invalida cache manualmente → Cache atualizado
```

### Problema Crítico: Invalidação Manual

#### Cenário de Risco
1. **Permissões Alteradas**: Admin modifica permissões de um usuário no banco de dados
2. **Cache Não Atualizado**: Se admin esquece de invalidar cache, permissões antigas permanecem
3. **Inconsistência**: Usuário pode ter:
   - **Acesso Negado Incorreto**: Permissões removidas, mas cache ainda permite acesso
   - **Acesso Concedido Incorreto**: Novas permissões adicionadas, mas cache não reflete mudança

#### Impacto
- **Segurança**: Usuário pode realizar ações não autorizadas
- **Funcionalidade**: Usuário pode ter acesso negado incorretamente
- **Compliance**: Riscos de auditoria e conformidade legal

### Soluções Recomendadas

#### Curto Prazo (Mitigação)
- **TTL Automático**: Implementar expiração automática do cache (ex: 15-30 minutos)
- **Check de Timestamp**: Comparar timestamp de última atualização de permissões com cache
- **Logs de Invalidação**: Registrar todas as invalidações manuais para auditoria

#### Médio Prazo (Correção)
- **Invalidação Baseada em Eventos**: Invalidar cache automaticamente quando permissões mudam
- **Pub/Sub Pattern**: Notificar todos os servidores quando cache precisa ser invalidado
- **Cache Distribuído**: Usar Redis com TTL e invalidação automática

#### Longo Prazo (Modernização)
- **JWT com Claims**: Tokens JWT contêm permissões (sem cache de servidor)
- **Authorization Service**: Serviço dedicado de autorização com cache inteligente
- **Real-time Updates**: WebSockets para atualizar permissões em tempo real

---

## Matriz de Permissões por Role

| Permissão | Admin | Operador | Consulta | Auditor |
|-----------|-------|----------|----------|---------|
| **Protesto:criar:título** | ✅ | ✅ | ❌ | ❌ |
| **Protesto:ler:título** | ✅ | ✅ | ✅ | ✅ |
| **Protesto:aprovacao:cancelamento** | ✅ | ⚠️ (limitado) | ❌ | ❌ |
| **Financeiro:executar:conciliação** | ✅ | ❌ | ❌ | ❌ |
| **Auth:criar:usuário** | ✅ | ❌ | ❌ | ❌ |
| **Auth:ler:auditoria** | ✅ | ❌ | ❌ | ✅ |
| **Relatórios:gerar:gerencial** | ✅ | ❌ | ❌ | ✅ |

Legenda:
- ✅ = Permissão total
- ⚠️ = Permissão parcial/limitada
- ❌ = Sem permissão
