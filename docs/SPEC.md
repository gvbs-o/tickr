# Especificação do Tickr

O Tickr é o produto de gestão de chamados da Aether Group. O objetivo é reescrever a aplicação do zero, modernizar a stack e melhorar a experiência de quem solicita, atende e acompanha chamados.

A [análise do legado](LEGACY_ANALYSIS.md) descreve o sistema em Streamlit, Python, DuckDB e Parquet. Suas telas, consultas, regras e integrações servem como referências. Cada jornada terá critérios de aceite próprios, sem obrigação de reproduzir o comportamento antigo.

## Jornadas candidatas para validação

| Participante | Necessidade | Melhoria proposta |
| --- | --- | --- |
| Solicitante | Abrir e acompanhar um chamado | Receber um protocolo único e consultar o andamento pelo histórico. |
| Atendente | Localizar, assumir e resolver chamados | Ver a fila atualizada após cada operação e evitar atribuições simultâneas conflitantes. |
| Supervisão | Acompanhar demanda e prazos | Consultar indicadores calculados sobre os mesmos dados da fila. |

Começar pela abertura até a entrada na fila. Definir campos mínimos, visibilidade, estado inicial e comportamento em caso de repetição ou falha antes de modelar os dados.

## Arquitetura e etapas

O [roadmap diário](ROADMAP.md) organiza o primeiro ciclo por tema, dependências e critérios de aceite.

A [arquitetura planejada](ARCHITECTURE.md) separa a interface React, a API FastAPI, as regras em Python e a persistência em PostgreSQL. A migração de stack é independente de uma eventual importação de dados históricos, cujo escopo permanece em aberto.

| Fase | Escopo |
| --- | --- |
| 0 — Fundação (atual) | Analisar o legado, inicializar o Git, reservar diretórios e documentar as decisões. |
| 1 — Backend (planejada) | Validar a primeira jornada, definir regras e critérios de aceite, projetar o modelo PostgreSQL e implementar serviços Python e API FastAPI. |
| 2 — Frontend (planejada) | Implementar primeiro a estrutura visual do [dashboard do Tickr no Figma](https://www.figma.com/design/xIcppQHY0k32S9tsbwBLL8/Tickr?node-id=3-5) em React com Vite e Tailwind CSS. Integrar os fluxos validados à API nas entregas seguintes. |
| 3 — Integração Aether Group (planejada) | Definir identidade visual, padronizar componentes e navegação e preparar a integração ao portfólio. |
| 4 — Validação e estabilização (planejada) | Testar as jornadas pelos novos critérios de aceite, verificar regressões e concorrência, revisar dependências e preparar eventual implantação. |
