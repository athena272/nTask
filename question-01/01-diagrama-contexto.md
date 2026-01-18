# Diagrama de Contexto do Sistema nTask

Este diagrama ilustra o nTask como um todo, seus principais módulos e as entidades externas com as quais interage, fornecendo uma visão macro do sistema.

```mermaid
C4Context
    title Sistema nTask - Diagrama de Contexto
    
    Person(user, "Usuário do Cartório", "Operadores, Administradores, Consulta")
    Person(auditor, "Auditor", "Acessa relatórios de auditoria e logs")
    
    System(nTask, "nTask System", "Plataforma de gestão integrada para operações de cartórios (Monolítico Modular)")
    
    System_Ext(cra, "CRA", "Central de Remessa de Arquivos (WS SOAP)")
    System_Ext(cenprot, "CENPROT", "Central Nacional de Protestos (API REST)")
    System_Ext(tjto, "TJTO", "Tribunal de Justiça do Tocantins")
    System_Ext(receita, "Receita Federal", "Validação CPF/CNPJ (Web Service)")
    
    Rel(user, nTask, "Utiliza", "HTTP/S")
    Rel(auditor, nTask, "Consulta relatórios em", "HTTP/S")
    
    Rel_L(nTask, cra, "Integra com", "Web Service SOAP + Arquivos")
    Rel_L(nTask, cenprot, "Integra com", "API REST + Certificado Digital")
    Rel_L(nTask, tjto, "Envia estatísticas para", "Dados Mensais")
    Rel_L(nTask, receita, "Consulta validação via", "Web Service")
```

## Elementos do Diagrama

### Usuários
- **Usuário do Cartório**: Operadores, administradores e perfis de consulta que utilizam o sistema diariamente
- **Auditor**: Usuário com permissões específicas para consultar relatórios de auditoria e logs

### Sistema Principal
- **nTask System**: Plataforma monolítica modular que centraliza todas as operações de gestão dos cartórios

### Sistemas Externos
- **CRA (Central de Remessa de Arquivos)**: Integração via Web Service SOAP e arquivos
- **CENPROT (Central Nacional de Protestos)**: Integração via API REST com certificado digital
- **TJTO (Tribunal de Justiça do Tocantins)**: Recebe estatísticas mensais do sistema
- **Receita Federal**: Consulta para validação de CPF/CNPJ via web service

## Observações

Este diagrama fornece uma visão de alto nível do ecossistema nTask, mostrando:
1. Os atores principais que interagem com o sistema
2. As integrações críticas com sistemas externos
3. Os protocolos de comunicação utilizados
