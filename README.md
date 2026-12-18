# Projeto de Agendamento de Consultas Médicas — Gestão de Riscos

## Descrição do projeto

Este repositório reúne os artefatos de um exercício de gerenciamento de riscos e comunicação aplicado ao desenvolvimento de um aplicativo móvel para agendamento de consultas médicas.

O aplicativo contempla cadastro de usuários, gestão da agenda médica, agendamento de consultas, notificações e integração com um sistema externo de prontuário. O projeto está em fase intermediária de desenvolvimento.

## Objetivo do exercício

Identificar e analisar riscos do projeto, definir estratégias de resposta para os riscos mais relevantes e elaborar uma comunicação objetiva para os stakeholders. A Inteligência Artificial Generativa foi utilizada como apoio à organização e elaboração inicial dos artefatos, com revisão crítica do conteúdo.

## Cenário considerado

O cenário é o estudo de caso proposto no material da unidade. Os principais desafios informados são:

- instabilidade na integração com o sistema externo de prontuário, associada à documentação insuficiente da API e a mudanças recentes no sistema externo;
- solicitações de alteração nos requisitos do fluxo de agendamento, incluindo novas validações e regras de negócio;
- aumento da carga de trabalho da equipe e dificuldade para cumprir os prazos inicialmente estimados.

A equipe é composta por quatro desenvolvedores e um tester. A integração com o sistema externo é crítica para a entrega.

## Organização do repositório

```text
projeto-agendamento-consultas/
├── README.md
├── riscos/
│   ├── identificacao.md
│   ├── analise.md
│   └── respostas.md
└── comunicacao/
    └── status-stakeholders.md
```

- `riscos/identificacao.md`: relação dos riscos identificados, suas descrições e contextos de ocorrência.
- `riscos/analise.md`: avaliação qualitativa de probabilidade, impacto, fatores condicionantes e prioridade.
- `riscos/respostas.md`: estratégias de resposta e ações propostas para os riscos prioritários.
- `comunicacao/status-stakeholders.md`: comunicação do status, riscos, ações em andamento e próximos passos em linguagem acessível.

## Critérios e premissas da análise

A avaliação qualitativa utiliza as classificações **Baixa, Média e Alta** para probabilidade e impacto. A prioridade resulta da combinação desses dois fatores e deve ser revisada conforme novas informações forem obtidas. Como o estudo de caso não apresenta dados históricos, datas, orçamento ou estimativas detalhadas, as classificações são avaliações iniciais, não medições definitivas.

As ações descritas são recomendações propostas para o cenário; não representam atividades confirmadas como já executadas.

## Uso de Inteligência Artificial Generativa

Um modelo de linguagem foi utilizado como apoio para estruturar a identificação de riscos, organizar a análise qualitativa, sugerir estratégias de resposta e elaborar a comunicação aos stakeholders. O conteúdo foi revisado para manter aderência às informações do cenário.

A IA pode sugerir riscos genéricos, deixar de considerar particularidades técnicas ou apresentar recomendações sem conhecer a capacidade real da equipe, os contratos e o histórico do projeto. Por isso, suas sugestões devem ser validadas pelo gerente do projeto e pela equipe. As classificações de probabilidade e impacto também exigem revisão à medida que surgirem evidências.

## Histórico de evolução

O repositório deve manter commits que representem a evolução dos artefatos. Sugestão de sequência:

1. `docs: cria estrutura inicial e README do projeto`
2. `docs: registra riscos identificados no cenário`
3. `docs: adiciona análise qualitativa dos riscos`
4. `docs: define estratégias de resposta aos riscos`
5. `docs: adiciona comunicação de status aos stakeholders`

