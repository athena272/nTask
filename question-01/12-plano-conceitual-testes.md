# Plano Conceitual de Testes

Este documento descreve os tipos de testes a serem priorizados para o sistema nTask, áreas de maior necessidade e as etapas para construir uma suíte de testes mínima viável (MVST - Minimum Viable Test Suite).

## Contexto e Premissas

### Situação Atual
- **Ausência de Testes Automatizados**: Sistema crítico 24/7 sem cobertura de testes
- **Risco Alto**: Qualquer alteração pode introduzir regressões
- **Modernização Planejada**: Testes são pré-requisito para modernização segura

### Objetivos do Plano
1. **Proteger Funcionalidades Existentes**: Evitar regressões durante modernização
2. **Validar Integrações Críticas**: CRA, CENPROT, Receita Federal, TJTO
3. **Garantir APIs Internas**: Validar contratos entre módulos
4. **Preparar Base para Modernização**: Suporte seguro a mudanças incrementais

---

## 1. Tipos de Testes a Priorizar

### 1.1 Testes de Integração de APIs Internas (PRIORIDADE MÁXIMA)

#### Justificativa
- **Crítico**: APIs são pontos de acoplamento entre módulos
- **Risco**: Mudanças em um módulo podem quebrar outros
- **Complexidade**: Comunicação HTTP entre módulos internos

#### Escopo
- **Endpoints a Testar**:
  - `/api/v1/protesto/*` - Ciclo de vida de títulos
  - `/api/v1/financeiro/*` - Movimentações financeiras
  - `/api/v1/relatorios/*` - Geração assíncrona de relatórios
  - `/api/v1/auth/*` - Validação de autenticação e permissões

#### Casos de Teste Prioritários

##### API: /api/v1/protesto/*
- **POST /api/v1/protesto**: Criar título válido
- **POST /api/v1/protesto**: Validar dados obrigatórios
- **POST /api/v1/protesto/{id}/pagamento**: Processar pagamento e gerar movimentação financeira
- **POST /api/v1/protesto/{id}/pagamento**: Validar integração Protesto → Financeiro
- **GET /api/v1/protesto/{id}**: Consultar título com todos os dados
- **PUT /api/v1/protesto/{id}**: Atualizar título com permissões adequadas

##### API: /api/v1/financeiro/*
- **GET /api/v1/financeiro/caixa**: Consultar saldo de caixa
- **GET /api/v1/financeiro/movimentacoes**: Filtrar movimentações por origem
- **POST /api/v1/financeiro/concilacao**: Processar conciliação bancária
- **Validação**: Movimentações geradas por Protesto aparecem em Financeiro

##### API: /api/v1/auth/*
- **POST /api/v1/auth/login**: Autenticação com credenciais válidas
- **POST /api/v1/auth/login**: Rejeitar credenciais inválidas
- **POST /api/v1/auth/validar-permissao**: Validar permissão específica
- **GET /api/v1/auth/perfil**: Retornar perfil do usuário autenticado
- **Validação**: Cache de permissões vs permissões do banco

##### API: /api/v1/relatorios/*
- **POST /api/v1/relatorios/solicitar**: Criar job de relatório
- **GET /api/v1/relatorios/{jobId}/status**: Consultar status do job
- **GET /api/v1/relatorios/{jobId}/download**: Download do relatório gerado
- **Validação**: Agregação de dados de múltiplos módulos

#### Ferramentas Recomendadas
- **PHPUnit + Laravel HTTP Testing**: Para testes de APIs Laravel
- **Postman/Newman**: Para testes de contratos via coleções automatizadas
- **Mockery**: Para mock de dependências externas

---

### 1.2 Testes de Integração Externa (PRIORIDADE ALTA)

#### Justificativa
- **Histórico de Problemas**: "Mudanças já causaram incidentes"
- **Risco Crítico**: Falhas em integrações podem paralisar operações
- **Dificuldade**: Integrações externas são difíceis de testar em ambiente de desenvolvimento

#### Escopo
- **CRA (Central de Remessa de Arquivos)**: SOAP + Arquivos
- **CENPROT (Central Nacional de Protestos)**: API REST + Certificado Digital
- **Receita Federal**: Validação CPF/CNPJ (Web Service)
- **TJTO (Tribunal de Justiça do Tocantins)**: Envio de estatísticas mensais

#### Estratégia de Testes

##### Ambiente de Teste/Homologação
- **Prioridade**: Obter credenciais e ambiente de homologação de cada integração
- **Dificuldade**: Alguns sistemas podem não ter ambiente de teste
- **Solução**: Mock/Stub quando ambiente não disponível

##### Casos de Teste Prioritários

##### CRA (Protesto → CRA)
- **Remessa de Arquivo Válido**: Formato correto, dados consistentes
- **Processamento de Resposta**: Confirmação e rejeição do CRA
- **Tratamento de Erros**: Timeout, falha de conexão, rejeição de arquivo
- **Idempotência**: Evitar duplicação em retry
- **Validação**: Arquivo gerado conforme especificação

##### CENPROT (Protesto → CENPROT)
- **Autenticação com Certificado**: Certificado válido, expirado, inválido
- **Registro de Título**: POST com dados válidos
- **Consulta de Título**: GET para buscar dados sincronizados
- **Tratamento de Erros**: 401, 503, timeout
- **Retry Logic**: Validar exponential backoff

##### Receita Federal (RCPJ → Receita Federal)
- **Validação CPF Válido**: Consulta e retorno de dados
- **Validação CNPJ Válido**: Consulta e retorno de dados empresariais
- **Tratamento de Indisponibilidade**: Fallback e cache
- **Rate Limiting**: Respeitar limites de consulta
- **Cache**: Validar TTL e atualização de cache

##### TJTO (Relatórios → TJTO)
- **Geração de Relatório Mensal**: Formato correto, dados completos
- **Envio no Prazo**: Validação de prazo mensal
- **Tratamento de Falha no Envio**: Retry e alertas
- **Conformidade de Dados**: Validação de formato e estrutura

#### Ferramentas Recomendadas
- **Mock Servers**: WireMock, Mountebank para simular serviços externos
- **VCR (Video Cassette Recorder)**: Gravar/respawsar requisições HTTP (PHP VCR)
- **Docker Containers**: Simular serviços externos em ambiente controlado

---

### 1.3 Testes Ponta a Ponta (E2E) para Fluxos Críticos (PRIORIDADE ALTA)

#### Justificativa
- **Fluxos de Negócio Críticos**: Garantir que operações essenciais funcionam end-to-end
- **Validação Completa**: Frontend + Backend + Banco de Dados + Integrações

#### Fluxos Críticos a Testar

##### Fluxo 1: Protesto Completo (Distribuição → Intimação → Pagamento → Financeiro)
```
1. Usuário cria título para protesto (Frontend)
2. Sistema distribui título (Backend)
3. Sistema registra intimação (Backend)
4. Usuário processa pagamento (Frontend)
5. Sistema gera movimentação financeira (Backend)
6. Sistema atualiza saldo de caixa (Backend)
7. Validação: Movimentação aparece em Financeiro
```

##### Fluxo 2: Registro de Empresa com Validação (RCPJ)
```
1. Usuário cadastra empresa (Frontend)
2. Sistema valida CNPJ com Receita Federal (Backend → Receita Federal)
3. Sistema salva dados validados (Backend → Database)
4. Usuário solicita certidão (Frontend)
5. Sistema gera certidão com dados validados (Backend)
6. Validação: Certidão contém dados corretos
```

##### Fluxo 3: Autenticação e Autorização (Auth)
```
1. Usuário faz login (Frontend)
2. Sistema valida credenciais (Backend → Auth)
3. Sistema consulta permissões (Backend → Database/Cache)
4. Usuário acessa módulo protegido (Frontend)
5. Sistema valida permissão via middleware (Backend → Auth)
6. Sistema permite/nega acesso (Backend → Frontend)
7. Validação: Acesso correto conforme permissões
```

##### Fluxo 4: Geração de Relatório Agregado (Relatórios)
```
1. Usuário solicita relatório gerencial (Frontend)
2. Sistema cria job assíncrono (Backend → Queue)
3. Sistema agrega dados de múltiplos módulos (Backend → Modules → Database)
4. Sistema gera relatório (Backend)
5. Sistema notifica conclusão (Backend → Frontend)
6. Usuário faz download do relatório (Frontend)
7. Validação: Relatório contém dados corretos de todos os módulos
```

#### Ferramentas Recomendadas
- **Selenium/Cypress**: Para testes E2E de frontend (AngularJS)
- **Laravel Dusk**: Para testes E2E de aplicações Laravel
- **Testcontainers**: Para banco de dados e serviços em testes E2E

---

### 1.4 Testes Unitários (PRIORIDADE MÉDIA)

#### Justificativa
- **Código Legado**: Código antigo pode ter lógica complexa embutida
- **Refatoração Segura**: Testes unitários permitem refatorar com confiança
- **Validação de Lógica de Negócio**: Garantir que regras críticas estão corretas

#### Áreas Prioritárias

##### Módulo Financeiro
- **Cálculo de Emolumentos**: Validar fórmulas e regras
- **Conciliação Bancária**: Algoritmos de matching
- **Repasses**: Cálculos de percentuais e valores

##### Módulo Protesto
- **Cálculo de Juros e Multas**: Regras de cálculo
- **Validação de Dados**: Regras de negócio para criação de títulos
- **Distribuição de Títulos**: Lógica de atribuição

##### Módulo Auth
- **Validação de Permissões**: Lógica de verificação granular
- **Cache de Permissões**: Invalidação e atualização
- **Timeout de Sessão**: Lógica de expiração e bloqueio

#### Ferramentas Recomendadas
- **PHPUnit**: Framework padrão para testes unitários em PHP/Laravel
- **Mockery**: Para mocks e stubs em PHP
- **Jest/Mocha**: Para testes unitários de JavaScript (se migrar frontend)

---

### 1.5 Testes de Performance (PRIORIDADE BAIXA)

#### Justificativa
- **Volume de Dados**: Milhões de registros históricos
- **Operação 24/7**: Sistema deve manter performance constante
- **Queries Complexas**: 200+ tabelas podem gerar queries lentas

#### Áreas a Monitorar
- **Queries ao Banco**: Tempo de resposta de queries críticas
- **APIs Internas**: Latência de chamadas entre módulos
- **Geração de Relatórios**: Performance de agregação de dados
- **Cache**: Hit rate e eficiência

#### Ferramentas Recomendadas
- **Laravel Telescope**: Para profiling de aplicações Laravel
- **Blackfire/New Relic**: Para APM (Application Performance Monitoring)
- **Apache JMeter**: Para testes de carga em APIs

---

## 2. Estratégia de Implementação (Roadmap)

### Fase 1: Fundação (0-3 meses)

#### Objetivo
Criar infraestrutura básica de testes e cobrir os fluxos mais críticos.

#### Tarefas
1. **Configurar Ambiente de Testes**
   - PHPUnit configurado para Laravel
   - Banco de dados de testes isolado
   - Mock/stub para integrações externas

2. **Testes de Integração de APIs Críticas**
   - `/api/v1/auth/*` - Prioridade máxima (base para tudo)
   - `/api/v1/protesto/{id}/pagamento` - Integração Protesto → Financeiro
   - Validação básica de contratos

3. **Testes E2E de Fluxo Crítico**
   - Fluxo de Protesto Completo (mínimo viável)
   - Fluxo de Autenticação e Autorização

#### Métrica de Sucesso
- **Cobertura**: 20-30% dos fluxos críticos
- **Automação**: Testes rodando em CI/CD básico

---

### Fase 2: Expansão (3-6 meses)

#### Objetivo
Ampliar cobertura para módulos principais e integrações externas.

#### Tarefas
1. **Testes de Todas as APIs Internas**
   - Cobertura completa de `/api/v1/*`
   - Validação de contratos entre módulos

2. **Testes de Integrações Externas**
   - CRA (com mock ou ambiente de homologação)
   - CENPROT (com certificado de teste)
   - Receita Federal (com cache/mock)

3. **Testes E2E Adicionais**
   - Fluxo RCPJ com validação
   - Fluxo de geração de relatórios

#### Métrica de Sucesso
- **Cobertura**: 50-60% dos fluxos principais
- **Integrações**: Testes para todas as integrações críticas

---

### Fase 3: Consolidação (6-12 meses)

#### Objetivo
Cobertura abrangente e testes de performance.

#### Tarefas
1. **Testes Unitários de Lógica de Negócio**
   - Cálculos financeiros
   - Validações críticas
   - Regras de negócio complexas

2. **Testes de Performance**
   - Queries críticas ao banco
   - Performance de APIs
   - Carga de trabalho típica

3. **CI/CD Completo**
   - Testes automáticos em cada commit
   - Relatórios de cobertura
   - Alertas de falhas

#### Métrica de Sucesso
- **Cobertura**: 70-80% dos fluxos principais
- **Performance**: Benchmarks estabelecidos
- **Automação**: CI/CD completo e confiável

---

## 3. Checklist de Cobertura Essencial

### Integrações Críticas (Obrigatório antes de mudanças)
- [ ] CRA: Remessa e processamento de arquivos
- [ ] CENPROT: Registro e consulta de títulos
- [ ] Receita Federal: Validação CPF/CNPJ com fallback
- [ ] TJTO: Geração e envio de estatísticas mensais

### Fluxos de Negócio Críticos (Obrigatório)
- [ ] Protesto: Ciclo completo (criação → pagamento → financeiro)
- [ ] RTD: Registro completo (protocolo → livro → certidão)
- [ ] RCPJ: Cadastro com validação (empresa → validação → certidão)
- [ ] Financeiro: Conciliação bancária e cálculo de emolumentos
- [ ] Auth: Login, validação de permissões, timeout, auditoria

### APIs Internas (Obrigatório)
- [ ] `/api/v1/auth/*` - Todos os endpoints
- [ ] `/api/v1/protesto/*` - CRUD completo + operações especiais
- [ ] `/api/v1/financeiro/*` - Consultas e operações críticas
- [ ] `/api/v1/relatorios/*` - Geração assíncrona e download

### Lógica de Negócio Crítica (Altamente Recomendado)
- [ ] Cálculos financeiros (emolumentos, repasses)
- [ ] Validações de dados (títulos, empresas, protocolos)
- [ ] Regras de autorização (permissões granulares)
- [ ] Cache de permissões (invalidação e consistência)

---

## 4. Ferramentas e Tecnologias Recomendadas

### PHP/Laravel (Backend)
- **PHPUnit**: Framework de testes unitários e integração
- **Laravel HTTP Testing**: Testes de APIs REST
- **Mockery**: Mocks e stubs
- **Laravel Dusk**: Testes E2E de aplicações web
- **Laravel Telescope**: Debugging e profiling

### Frontend (AngularJS → Futuro)
- **Karma + Jasmine**: Testes unitários (AngularJS atual)
- **Protractor**: Testes E2E (AngularJS atual)
- **Cypress/Selenium**: Testes E2E (modernos)

### Integrações e Mocking
- **WireMock/Mountebank**: Mock de serviços HTTP
- **VCR (PHP VCR)**: Gravar/reproduzir requisições HTTP
- **Docker/Testcontainers**: Ambientes isolados

### CI/CD e Automação
- **GitHub Actions/GitLab CI**: Pipeline de CI/CD
- **PHPUnit Code Coverage**: Relatórios de cobertura
- **SonarQube**: Análise de qualidade de código

---

## 5. Métricas e KPIs

### Cobertura de Código
- **Meta Inicial**: 20-30% (fase 1)
- **Meta Intermediária**: 50-60% (fase 2)
- **Meta Final**: 70-80% (fase 3)

### Cobertura de Funcionalidades
- **Fluxos Críticos**: 100% (obrigatório)
- **APIs Internas**: 100% (obrigatório)
- **Integrações Externas**: 100% (obrigatório)
- **Fluxos Secundários**: 60-80% (recomendado)

### Tempo de Execução
- **Testes Unitários**: < 1 minuto
- **Testes de Integração**: < 5 minutos
- **Testes E2E**: < 15 minutos
- **Suíte Completa**: < 30 minutos

---

## 6. Conclusão

A implementação de testes automatizados é **pré-requisito crítico** para a modernização segura do sistema nTask. A estratégia deve focar em:

1. **Proteger o que funciona**: Testes de integração e E2E para fluxos críticos
2. **Validar integrações frágeis**: CRA, CENPROT e outras integrações externas
3. **Preparar para mudanças**: Base sólida para modernização incremental

A priorização deve seguir: **APIs Internas > Integrações Externas > E2E > Unitários > Performance**.
