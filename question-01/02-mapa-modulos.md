# Mapa de Módulos e Dependências Internas

Este mapa detalha as relações entre os 7 módulos principais do sistema nTask, destacando as dependências críticas.

```mermaid
graph TD
    Auth --> Protesto
    Auth --> RTD
    Auth --> RCPJ
    Auth --> CP
    Auth --> Financeiro
    Auth --> Relatorios
    
    Protesto --> Financeiro
    CP --> Protesto
    CP --> RTD
    CP --> RCPJ
    
    Relatorios --> Protesto
    Relatorios --> RTD
    Relatorios --> RCPJ
    Relatorios --> CP
    Relatorios --> Financeiro
    Relatorios --> Auth
    
    style Auth fill:#d32f2f,stroke:#fff,stroke-width:2px,color:#fff
    style Relatorios fill:#1976d2,stroke:#fff,stroke-width:2px,color:#fff
    style Protesto fill:#388e3c,stroke:#fff,stroke-width:2px,color:#fff
    style Financeiro fill:#f57c00,stroke:#fff,stroke-width:2px,color:#fff
```

## Legenda das Dependências

### Dependência Crítica: Auth → Todos
- **Descrição**: O módulo de Autenticação (Auth) é a base de segurança e acesso para todos os demais módulos
- **Natureza**: Centraliza autenticação, permissões e controle de sessões
- **Impacto**: Qualquer falha ou mudança no Auth impacta diretamente todos os outros módulos
- **Risco**: ALTO - É um ponto de estrangulamento único

### Dependência de Negócio: Protesto → Financeiro
- **Descrição**: Pagamentos de títulos protestados geram movimentações financeiras
- **Natureza**: Integração de fluxo de negócio - uma ação em Protesto origina registro em Financeiro
- **Impacto**: Mudanças em Protesto podem requerer ajustes em Financeiro
- **Risco**: MÉDIO - Acoplamento de dados e regras de negócio

### Dependência de Origem: CP → Protesto/RTD/RCPJ
- **Descrição**: O módulo de Controle de Processos pode originar processos em qualquer módulo operacional
- **Natureza**: Relação de coordenação - CP gerencia workflows que afetam os módulos operacionais
- **Impacto**: Processos criados no CP precisam ser rastreados nos módulos de destino
- **Risco**: MÉDIO - Coordenação de estado entre múltiplos módulos

### Dependência de Agregação: Relatórios → Todos
- **Descrição**: O módulo de Relatórios consolida dados de todos os outros módulos
- **Natureza**: Leitura e agregação de dados - não causa efeitos colaterais
- **Impacto**: Mudanças no schema ou na estrutura de dados dos módulos podem afetar relatórios
- **Risco**: BAIXO - Geralmente é um consumidor de dados, não modifica os módulos fonte

## Análise de Acoplamento

### Pontos de Alto Acoplamento
1. **Auth**: Dependente por todos os módulos - ponto crítico único
2. **Financeiro**: Recebe dados de Protesto - acoplamento de regras de negócio
3. **CP**: Orquestra processos em múltiplos módulos - acoplamento operacional

### Módulos com Baixo Acoplamento
- **RTD**: Principalmente independente, exceto Auth e Relatórios
- **RCPJ**: Principalmente independente, exceto Auth e Relatórios

## Recomendações para Modernização

1. **Auth deve ser modernizado com extremo cuidado** - qualquer mudança precisa ser reversível e testada exaustivamente
2. **Isolar a comunicação Protesto → Financeiro** - considerar event-driven ou message queue para desacoplar
3. **Relatórios podem ser modernizados primeiro** - baixo risco de impacto em outros módulos
