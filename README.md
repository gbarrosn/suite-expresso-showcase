# Suíte Expresso | Gestão operacional multiplataforma

**Uma experiência integrada para acompanhar a operação, do registro em campo à visão gerencial.**

A Suíte Expresso é um case de desenvolvimento de aplicações Android e desktop para apoiar rotinas distribuídas de atendimento e gestão.

## Problema

Quando solicitações, visitas, frequência e acompanhamento gerencial ficam em ferramentas separadas, a informação perde contexto. Equipes técnicas precisam responder rapidamente, enquanto gestores precisam enxergar o estado das demandas sem duplicar o trabalho.

## Solução

| Fluxo | O que a aplicação organiza |
| --- | --- |
| Chamados | Abertura, priorização, atribuição, filtros, atualização e acompanhamento. |
| Visitas técnicas | Registro e acompanhamento de atividades vinculadas às demandas. |
| Frequência e rotinas | Consulta e tratamento de informações de ponto conforme as responsabilidades. |
| Gestão | Relatórios, indicadores e integração com serviços existentes. |
| Mobilidade | Aplicações Android e desktop, com fluxos adequados a cada dispositivo. |

## Fluxo de acompanhamento (exemplo fictício)

```mermaid
flowchart LR
  A["Solicitante registra demanda"] --> B["Fila por área"]
  B --> C["Equipe técnica acompanha"]
  C --> D["Atualização / resolução"]
  D --> E["Histórico e relatório"]
  C --> F["Notificações contextuais"]
  F --> A
```

O exemplo ilustra o percurso de um chamado de manutenção. A solicitação ganha responsável, registros de acompanhamento e um histórico consultável, com informações que também apoiam a elaboração de relatórios.

## Decisões técnicas

- Android com Kotlin e Jetpack Compose; desktop com Electron, React e TypeScript.
- Integração com serviços, Google Apps Script e Firebase para sincronização e notificações.
- Autenticação e autorização centralizadas para preservar as responsabilidades de cada função.
- Interfaces com temas claro e escuro, filtros e adaptação aos diferentes contextos de trabalho.
- Relatórios gerenciais que transformam registros operacionais em informação organizada.

## Escopo

Case técnico de experiência em desenvolvimento. Os diagramas acima são representações conceituais e o exemplo é fictício. Não são divulgados dados de atendimento, informações de colaboradores, sistemas internos, credenciais, código institucional ou marcas governamentais.

O código de produção permanece em ambiente privado. Esta vitrine não é um canal oficial do órgão nem uma oferta de licenciamento do sistema institucional.

[Ver perfil de Gabriel Barros](https://github.com/gbarrosn)
