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

## Idealização e evolução da solução

A ideia nasceu da necessidade de unificar ferramentas e rotinas que eram acessadas separadamente. Em vez de criar mais uma ferramenta isolada, o projeto propõe uma experiência integrada de trabalho, com módulos de chamados, visitas, frequência e gestão que se complementam. A identidade e as permissões de cada perfil orientam a navegação; integrações com serviços existentes preservam o contexto de trabalho e possibilitam levar os registros do atendimento e da operação até a visão gerencial. O desenho mantém a experiência desktop voltada ao acompanhamento e à gestão, enquanto a experiência móvel atende às atividades em campo.

## Demonstração desktop: da gestão ao registro individual

As imagens abaixo são capturas da interface em execução local, com dados, unidades e registros fictícios. Identificações foram ocultadas e nenhum portal, conta ou banco de produção foi acessado. Não são métricas reais de operação.

### 1. Gestão geral do ponto
A gerência parte dos indicadores consolidados de jornada e ocorrências para comparar as unidades e priorizar a conferência.

![Gestão geral do ponto](assets/02-gestao-geral-jornada.png)

### 2. Visão da unidade
O responsável acompanha marcações incompletas e justificativas pendentes, com resumo por período e por semana.

![Visão da unidade](assets/04-acompanhamento-unidade.png)

### 3. Acompanhamento diário
A grade semanal torna visíveis os dias sem pendência, as marcações incompletas e os registros ausentes. O operador pode filtrar ocorrências.

![Acompanhamento diário](assets/05-conferencia-semanal.png)

### 4. Conferência de um registro
Ao selecionar o dia, o operador consulta o horário previsto, as marcações existentes e a pendência antes de seguir para a conferência.

![Conferência de um registro](assets/06-detalhe-diario.png)

### 5. Acompanhamento de chamados
As solicitações podem ser pesquisadas, filtradas e acompanhadas a partir de uma área própria, com acesso conforme o perfil.

![Acompanhamento de chamados](assets/07-chamados.png)

## Escopo

Case técnico de experiência em desenvolvimento. Os diagramas acima são representações conceituais e o exemplo é fictício. Não são divulgados dados reais de atendimento, informações pessoais de colaboradores, endereços de sistemas internos, credenciais, código institucional ou marcas governamentais.

O código de produção permanece em ambiente privado. Esta vitrine não é um canal oficial do órgão nem uma oferta de licenciamento do sistema institucional.

[Ver perfil de Gabriel Barros](https://github.com/gbarrosn)
