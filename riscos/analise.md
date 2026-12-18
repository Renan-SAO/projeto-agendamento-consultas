# Etapa 2 — Análise Qualitativa dos Riscos

## Critérios utilizados

A probabilidade representa a chance estimada de o risco ocorrer; o impacto representa a consequência potencial sobre prazo, escopo, qualidade ou entrega.

- **Baixa:** possibilidade ou consequência limitada.
- **Média:** possibilidade ou consequência relevante, que exige acompanhamento e ação planejada.
- **Alta:** possibilidade elevada ou consequência grave para os objetivos do projeto.

A prioridade é uma avaliação qualitativa inicial. Riscos com probabilidade e impacto altos recebem prioridade alta; combinações intermediárias recebem prioridade média. Como o cenário não fornece dados históricos ou métricas, as classificações devem ser revistas com a equipe.

## Análise estruturada

| ID | Risco | Probabilidade | Impacto | Prioridade | Justificativa e fatores condicionantes |
|---|---|---|---|---|---|
| R01 | Instabilidade na integração com o prontuário | Alta | Alta | Alta | A instabilidade já foi observada no cenário. A falta de documentação clara da API e as mudanças recentes no sistema externo aumentam a chance de novas falhas. O impacto é alto porque a integração é crítica para a entrega. |
| R02 | Mudanças de requisitos no fluxo de agendamento | Alta | Alta | Alta | Já existem solicitações de alteração. A frequência e a extensão das mudanças, a clareza dos critérios de aceite e a aprovação formal dos stakeholders influenciam o risco. Alterações podem gerar retrabalho e afetar funcionalidades existentes. |
| R03 | Atraso no cronograma | Alta | Alta | Alta | A equipe já relata dificuldades para cumprir as estimativas iniciais. O risco aumenta com retrabalho, dependências externas, novas demandas e ausência de replanejamento. Pode comprometer a data de entrega. |
| R04 | Sobrecarga da equipe e queda de qualidade | Média | Alta | Alta | A equipe é pequena — quatro desenvolvedores e um tester — e o volume de trabalho aumentou. A quantidade de atividades simultâneas, a priorização e a disponibilidade de apoio influenciam a ocorrência. A pressão pode reduzir revisão e cobertura de testes. |
| R05 | Falhas de validação e regressões no agendamento | Média | Alta | Alta | Novas regras podem afetar fluxos já implementados. O risco depende da qualidade dos critérios de aceite, da cobertura dos testes, do tempo disponível para regressão e da comunicação entre desenvolvimento e tester. |
| R06 | Dependência de terceiros para resolver a integração | Média | Alta | Alta | Parte da solução depende de informações e possíveis ajustes no sistema externo. O tempo de resposta do fornecedor, a disponibilidade de documentação e a existência de um canal técnico de suporte são fatores condicionantes. |
| R07 | Comunicação insuficiente sobre impactos e mudanças | Média | Média | Média | Sem registro e avaliação compartilhada, os stakeholders podem tomar decisões sem conhecer os impactos. A existência de reuniões de acompanhamento, responsáveis pelas aprovações e registro de decisões influencia o risco. |

## Principais impactos no projeto

1. **Prazo:** instabilidade da integração, alterações de requisitos e retrabalho podem prolongar o desenvolvimento e os testes.
2. **Escopo:** novas regras de agendamento podem ampliar o trabalho previsto e exigir revisão do que será entregue.
3. **Qualidade:** pressão sobre a equipe e tempo insuficiente para testes podem permitir defeitos e regressões.
4. **Entrega e dependências:** a falha de uma integração crítica ou a demora de resposta do terceiro pode impedir a validação completa do fluxo de prontuário.
5. **Alinhamento:** comunicação insuficiente pode gerar expectativas diferentes sobre funcionalidades, prioridades e datas.

## Riscos que exigem atenção imediata

Os riscos R01, R02 e R03 merecem acompanhamento imediato: a integração já apresenta instabilidade, existem solicitações de mudança no fluxo e a equipe relata dificuldade com os prazos. R04, R05 e R06 também são prioritários por poderem agravar esses problemas. A avaliação deve ser atualizada após levantamento técnico, revisão do cronograma e alinhamento com os stakeholders.
