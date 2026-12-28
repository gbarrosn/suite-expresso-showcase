# Suíte Expresso

Vitrine pública de um sistema de gestão operacional multiplataforma desenvolvido para o contexto do Expresso Cidadão.

## Problema

Equipes de diferentes unidades precisam acompanhar chamados, visitas técnicas e rotinas administrativas em fluxos distribuídos.

## Solução

Aplicações Android e desktop reúnem o acompanhamento operacional, com notificações, relatórios e integração de serviços.

## Funcionalidades

- Abertura, atribuição e acompanhamento de chamados.
- Registro de visitas técnicas e relatórios.
- Consulta e tratamento de divergências de frequência.
- Painéis gerenciais e acesso conforme permissões.

## Arquitetura

```mermaid
flowchart LR
  A[Android] --> S[Serviços de integração]
  D[Desktop] --> S
  S --> P[Persistência]
  S --> N[Notificações]
```

## Tecnologias

Kotlin, Jetpack Compose, Electron, React, TypeScript, Google Apps Script e Firebase.

## Demonstração

Uma demonstração interativa com dados fictícios está em preparação no portfólio. Consulte o [perfil profissional](https://github.com/gbarrosn) para acompanhar a publicação.

## Escopo desta vitrine

Documentação resumida para apresentação profissional. O código de produção e os dados operacionais permanecem privados. A divulgação de imagens e demonstrações depende de revisão e autorização.

[Perfil profissional](https://github.com/gbarrosn)
