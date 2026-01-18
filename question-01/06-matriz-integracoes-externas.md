# Matriz de Integrações Externas

Esta matriz detalha cada integração externa do sistema nTask, incluindo criticidade, fluxo de dados, módulos envolvidos e pontos de atenção.

| Sistema | Função | Protocolo | Criticidade | Sentido do Fluxo | Módulos Internos | Formatos de Dados | Pontos de Atenção |
|---------|--------|-----------|-------------|------------------|------------------|-------------------|-------------------|
| **CRA** (Central de Remessa de Arquivos) | Remessa de arquivos | Web Service SOAP + Arquivos | **CRÍTICA** | Bidirecional (Envia/Recebe) | Protesto | XML (SOAP), Arquivos TXT/CSV | Comportamentos não documentados, mudanças já causaram incidentes |
| **CENPROT** (Central Nacional de Protestos) | Gestão de protestos | API REST + Certificado Digital | **CRÍTICA** | Bidirecional (Envia/Recebe) | Protesto | JSON (REST), Certificado X.509 | Requer certificado digital válido, protocolo sensível a mudanças |
| **TJTO** (Tribunal de Justiça do Tocantins) | Envio de estatísticas mensais | Dados Mensais (Protocolo não especificado) | **ALTA** | Unidirecional (Envia) | Relatórios | Provavelmente XML ou formato estruturado | Periodicidade fixa (mensal), pode ter impacto legal se não enviar |
| **Receita Federal** | Validação de CPF/CNPJ | Consulta via Web Service | **ALTA** | Unidirecional (Consulta) | RCPJ | XML ou JSON (depende do WS) | Disponibilidade pode variar, rate limiting possível |

## Detalhamento por Integração

### 1. CRA (Central de Remessa de Arquivos)

#### Contexto
- **Sistema**: Central oficial para remessa de arquivos de protesto
- **Responsabilidade**: Receber e processar arquivos de títulos para protesto

#### Características Técnicas
- **Protocolo**: SOAP (Simple Object Access Protocol) via Web Service
- **Complemento**: Transferência de arquivos (provavelmente FTP, SFTP ou HTTP upload)
- **Formato de Dados SOAP**: XML estruturado conforme WSDL
- **Formato de Arquivos**: TXT, CSV ou formato específico do CRA

#### Fluxo Esperado
```
nTask (Protesto Module) → Prepara dados de títulos → Gera arquivo
→ Envia via Web Service SOAP (metadados/confirmação)
→ Transfere arquivo físico
→ CRA processa e retorna confirmação/rejeição
→ nTask atualiza status dos títulos
```

#### Módulos Envolvidos
- **Principal**: Módulo Protesto
- **Secundário**: Possivelmente Financeiro (para títulos pagos que não devem ser remetidos)

#### Criticidade: CRÍTICA
- **Impacto de Falha**: 
  - Títulos não são oficialmente registrados para protesto
  - Cartório não cumpre obrigação legal
  - Possível perda de receita e problemas legais
- **Frequência**: Diária (presumido - operações diárias críticas)
- **Tolerância a Falhas**: Zero - deve funcionar todos os dias

#### Pontos de Atenção Críticos
1. **Comportamentos Não Documentados**: Integrações já causaram incidentes devido a mudanças não comunicadas
2. **Formato de Arquivo**: Mudanças no formato podem quebrar a integração silenciosamente
3. **Tratamento de Erros**: Rejeições do CRA precisam ser tratadas adequadamente
4. **Idempotência**: Retentativas podem gerar duplicatas - necessário controle

#### Hipóteses de Implementação
- Provavelmente usa biblioteca SOAP do PHP (nusoap, SoapClient)
- Arquivos enviados via SFTP ou HTTP POST multipart
- Queue para processamento assíncrono de remessas
- Logs detalhados de todas as transações

---

### 2. CENPROT (Central Nacional de Protestos)

#### Contexto
- **Sistema**: Central nacional para gestão de protestos
- **Responsabilidade**: Manter registro nacional de títulos protestados

#### Características Técnicas
- **Protocolo**: API REST (padrão moderno)
- **Autenticação**: Certificado Digital X.509
- **Formato de Dados**: JSON (presumido - REST geralmente usa JSON)
- **HTTPS**: Comunicação criptografada obrigatória

#### Fluxo Esperado
```
nTask (Protesto Module) → Consulta/Registra título via REST API
→ Envia certificado digital para autenticação
→ CENPROT valida certificado e processa
→ Retorna resposta JSON com status
→ nTask sincroniza dados localmente
```

#### Módulos Envolvidos
- **Principal**: Módulo Protesto
- **Secundário**: Possivelmente Relatórios (para estatísticas)

#### Criticidade: CRÍTICA
- **Impacto de Falha**:
  - Títulos não registrados nacionalmente
  - Perda de conformidade legal
  - Impacto em consultas de outros cartórios
- **Frequência**: Em tempo real (presumido - gestão contínua)
- **Tolerância a Falhas**: Muito baixa - afeta operação do dia

#### Pontos de Atenção Críticos
1. **Certificado Digital**: Deve estar válido e renovado antes do vencimento
2. **Mudanças na API**: Versões da API podem mudar sem aviso
3. **Rate Limiting**: CENPROT pode limitar requisições por minuto/hora
4. **Sincronização**: Dados locais devem manter consistência com CENPROT

#### Hipóteses de Implementação
- Usa Guzzle HTTP Client ou similar para chamadas REST
- Certificado armazenado de forma segura (não em código)
- Retry logic com exponential backoff
- Cache de consultas frequentes

---

### 3. TJTO (Tribunal de Justiça do Tocantins)

#### Contexto
- **Sistema**: Tribunal de Justiça do estado
- **Responsabilidade**: Receber estatísticas mensais de operações do cartório

#### Características Técnicas
- **Protocolo**: Não especificado (pode ser web service, email, FTP, ou portal)
- **Frequência**: Mensal (obrigatório)
- **Formato de Dados**: Provavelmente XML estruturado ou formato específico do tribunal

#### Fluxo Esperado
```
nTask (Relatórios Module) → Gera relatório estatístico mensal
→ Agrega dados de todos os módulos relevantes
→ Formata conforme especificação do TJTO
→ Envia via protocolo específico (web service/arquivo/portal)
→ TJTO confirma recebimento (ou não)
```

#### Módulos Envolvidos
- **Principal**: Módulo Relatórios
- **Fontes de Dados**: Todos os módulos operacionais (Protesto, RTD, RCPJ, CP, Financeiro)

#### Criticidade: ALTA
- **Impacto de Falha**:
  - Obrigação legal não cumprida
  - Possível multa ou sanção administrativa
  - Prejuízo à relação institucional
- **Frequência**: Mensal (deadline específico - provavelmente dia X de cada mês)
- **Tolerância a Falhas**: Baixa - há prazo legal, mas não é diário

#### Pontos de Atenção Críticos
1. **Prazo Fixo**: Deve enviar no prazo determinado (ex: até dia 10 de cada mês)
2. **Formato Específico**: Formato pode mudar conforme legislação
3. **Conformidade de Dados**: Dados devem estar corretos e auditáveis
4. **Automática vs Manual**: Processo deve ser automático ou ter alertas claros

#### Hipóteses de Implementação
- Job agendado (cron) para geração automática
- Template/configuração para formato de saída
- Notificações de sucesso/falha do envio
- Histórico de envios anteriores

---

### 4. Receita Federal

#### Contexto
- **Sistema**: Órgão federal para validação de documentos fiscais
- **Responsabilidade**: Validar CPF/CNPJ e dados de pessoas físicas/jurídicas

#### Características Técnicas
- **Protocolo**: Web Service (provavelmente SOAP ou REST)
- **Formato de Dados**: XML ou JSON (depende do web service específico)
- **Autenticação**: Possivelmente token ou certificado digital

#### Fluxo Esperado
```
nTask (RCPJ Module) → Cadastro/Consulta de empresa
→ Envia CPF/CNPJ para validação
→ Receita Federal valida e retorna dados básicos
→ nTask atualiza cadastro com dados validados
→ Usa dados para emissão de certidões
```

#### Módulos Envolvidos
- **Principal**: Módulo RCPJ (Registro Civil de Pessoas Jurídicas)
- **Secundário**: Possivelmente RTD (para validação de documentos)

#### Criticidade: ALTA
- **Impacto de Falha**:
  - Dados de empresas podem estar desatualizados
  - Certidões podem conter informações incorretas
  - Problemas de conformidade legal
- **Frequência**: On-demand (a cada cadastro/consulta)
- **Tolerância a Falhas**: Média - pode funcionar offline temporariamente com cache

#### Pontos de Atenção Críticos
1. **Disponibilidade**: Web Service pode estar temporariamente indisponível
2. **Rate Limiting**: Pode ter limite de consultas por minuto/hora
3. **Cache**: Dados podem ser cacheados (risco de desatualização)
4. **Fallback**: Sistema deve funcionar mesmo se validação falhar (com ressalvas)

#### Hipóteses de Implementação
- Cache de consultas recentes (TTL configurável)
- Retry automático em caso de falha temporária
- Modo degradado se serviço indisponível
- Logs de todas as consultas para auditoria

---

## Análise Transversal de Integrações

### Padrões Comuns de Riscos
1. **Mudanças Não Comunicadas**: Todas as integrações podem mudar sem aviso prévio
2. **Tratamento de Erros**: Cada integração precisa de estratégia específica de retry/fallback
3. **Logging e Auditoria**: Todas as integrações críticas devem ter logs detalhados
4. **Testes de Integração**: Difícil testar sem ambiente de homologação

### Priorização para Estabilização
1. **CRA e CENPROT** (Críticas): Prioridade máxima - impactam operação diária
2. **Receita Federal** (Alta): Prioridade alta - necessário para cadastros
3. **TJTO** (Alta, mas mensal): Prioridade média - menos frequente, mas com prazo fixo

### Estratégias de Isolamento
- Circuit breakers para evitar cascata de falhas
- Queue para processamento assíncrono (onde aplicável)
- Cache estratégico para reduzir dependência externa
- Health checks periódicos de cada integração
- Alertas proativos para falhas de integração
