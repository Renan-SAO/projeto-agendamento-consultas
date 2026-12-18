# Etapa 1 — Identificação de Riscos

## Contexto

O projeto está em fase intermediária de desenvolvimento de um aplicativo móvel para agendamento de consultas médicas. O produto contempla cadastro de usuários, gestão da agenda médica, agendamento de consultas, notificações e integração com um sistema externo de prontuário.

A equipe é formada por quatro desenvolvedores e um tester. A integração com o sistema externo é crítica para a entrega. A identificação abaixo considera os desafios descritos no estudo de caso e possíveis eventos relacionados a eles.

## Riscos identificados

| ID | Risco | Descrição | Contexto em que pode ocorrer |
|---|---|---|---|
| R01 | Instabilidade na integração com o prontuário | A comunicação entre o aplicativo e o sistema externo pode falhar ou apresentar comportamento inconsistente, impedindo ou prejudicando o acesso e o envio de informações necessárias. | Durante o desenvolvimento, testes integrados e operação dos fluxos que dependem do prontuário, especialmente porque a documentação da API é insuficiente e o sistema externo sofreu mudanças recentes. |
| R02 | Mudanças de requisitos no fluxo de agendamento | Alterações solicitadas pelos stakeholders podem ampliar ou modificar regras de negócio e validações já implementadas. | Quando novas necessidades são apresentadas durante a fase intermediária, exigindo reavaliação de funcionalidades concluídas ou em andamento. |
| R03 | Atraso no cronograma | A equipe pode não concluir as atividades nos prazos inicialmente estimados. | Diante do aumento da carga de trabalho, das correções da integração e do retrabalho causado por mudanças de requisitos. |
| R04 | Sobrecarga da equipe e queda de qualidade | O volume de trabalho concentrado em quatro desenvolvedores e um tester pode reduzir o tempo disponível para revisão, testes e correção adequada. | Quando atividades adicionais são incorporadas sem replanejamento ou quando vários problemas críticos precisam ser tratados simultaneamente. |
| R05 | Falhas de validação e regressões no agendamento | Alterações nas regras de negócio podem provocar erros em funcionalidades existentes ou deixar cenários importantes sem cobertura de testes. | Durante a implementação de novas validações, ajustes no fluxo de agendamento e integração entre módulos. |
| R06 | Dependência de terceiros para resolver a integração | A equipe pode ficar impedida de avançar caso precise de esclarecimentos, correções ou mudanças sob responsabilidade do fornecedor do sistema de prontuário. | Quando a documentação da API não esclarece o comportamento esperado ou quando alterações no sistema externo exigem suporte de sua equipe responsável. |
| R07 | Comunicação insuficiente sobre impactos e mudanças | Stakeholders podem não compreender as consequências das alterações solicitadas ou dos problemas técnicos para prazo, escopo e entrega. | Quando decisões e mudanças são discutidas sem registro, avaliação de impacto ou atualização compartilhada do status do projeto. |

## Observação

Os riscos são eventos possíveis, não problemas adicionais confirmados. A análise qualitativa da próxima etapa estima sua relevância com base nas informações disponíveis no estudo de caso.
