# Etapa 3 — Estratégias de Resposta aos Riscos

As estratégias abaixo priorizam os riscos de maior relevância identificados na análise qualitativa. As ações são propostas para o cenário e devem ser acordadas com os responsáveis pelo projeto.

| ID | Estratégia | Justificativa | Ações propostas |
|---|---|---|---|
| R01 — Instabilidade na integração com o prontuário | **Mitigar** | A integração é crítica e não pode ser simplesmente retirada do escopo. É necessário reduzir a probabilidade de falhas e seus efeitos. | Realizar reunião técnica com os responsáveis pelo sistema externo; documentar os endpoints, dados, respostas e erros observados; criar testes específicos de integração; validar mudanças da API em ambiente de testes antes de incorporá-las; monitorar falhas e manter registro dos defeitos. |
| R02 — Mudanças de requisitos | **Mitigar** | As solicitações podem ser legítimas, mas sua incorporação sem controle gera retrabalho e amplia o escopo. | Registrar cada solicitação; esclarecer a regra de negócio e os critérios de aceite; avaliar impacto em prazo, custo, qualidade e funcionalidades existentes; priorizar com os stakeholders; aprovar e atualizar o backlog antes de iniciar a implementação. |
| R03 — Atraso no cronograma | **Mitigar** | O atraso já é uma preocupação relatada. O replanejamento permite tornar as expectativas mais realistas e concentrar esforços nas entregas essenciais. | Revisar as estimativas com a equipe; identificar dependências e caminho crítico; priorizar integração e fluxo principal de agendamento; dividir atividades em entregas menores; comunicar impactos e atualizar previsões de prazo. |
| R04 — Sobrecarga da equipe e queda de qualidade | **Mitigar** | A equipe possui capacidade limitada e a pressão pode comprometer a qualidade. | Reavaliar a distribuição de tarefas; limitar atividades simultâneas; negociar prioridades e escopo; reservar capacidade para testes e correções; acompanhar carga de trabalho e impedimentos nas reuniões de acompanhamento. |
| R05 — Falhas de validação e regressões | **Mitigar** | Testes direcionados e de regressão reduzem a chance de que novas regras prejudiquem funções já existentes. | Atualizar casos de teste com as novas regras; revisar critérios de aceite com stakeholders; testar cenários positivos, negativos e limites; executar regressão nos fluxos de cadastro, agenda e agendamento; registrar evidências e defeitos. |
| R06 — Dependência de terceiros | **Mitigar** | A dependência não pode ser eliminada facilmente, mas seus efeitos podem ser reduzidos com alinhamento e planejamento. | Definir contato técnico e canal de escalonamento; formalizar dúvidas e solicitações; acompanhar prazos de resposta; registrar mudanças comunicadas pelo fornecedor; planejar atividades internas que possam avançar enquanto a integração é esclarecida, sem assumir comportamento não validado da API. |
| R07 — Comunicação insuficiente | **Mitigar** | Comunicação frequente e registro de decisões reduzem desalinhamentos e mudanças não avaliadas. | Manter atualização periódica de status; registrar decisões, riscos, responsáveis e pendências; comunicar impactos das mudanças antes da aprovação; apresentar opções e consequências de prazo e escopo aos stakeholders. |

## Estratégia considerada mais importante

A mitigação do **R01 — Instabilidade na integração com o prontuário** é considerada a mais importante. A integração foi definida no cenário como crítica para a entrega e já apresenta instabilidade. Sem compreender e validar o comportamento da API, o aplicativo pode não conseguir completar corretamente os fluxos que dependem do prontuário.

Por isso, a prioridade é estabelecer alinhamento técnico com os responsáveis pelo sistema externo, esclarecer a documentação, testar a integração de forma isolada e acompanhar as falhas. Em paralelo, o gerente do projeto deve manter os stakeholders informados sobre os impactos e as dependências.

## Acompanhamento

Cada risco deve ter um responsável definido pela equipe do projeto, com ações, prazo e situação registrados. A probabilidade e o impacto devem ser reavaliados periodicamente e sempre que houver mudança relevante no sistema externo, nos requisitos ou na capacidade da equipe. Caso uma ação não reduza o risco como esperado, a estratégia deve ser revista.
