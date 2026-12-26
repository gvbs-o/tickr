# Especificação do Tickr

O Tickr é o produto de gestão de chamados da Aether Group. A migração gradual deve preservar os fluxos de atendimento, as regras operacionais e os resultados das consultas enquanto separa interface, serviços e persistência.

## Arquitetura

O legado combina Python, Streamlit, Pandas, DuckDB, Parquet e uma API de usuários com variantes locais. A [análise](LEGACY_ANALYSIS.md) registra as evidências e incertezas.

O destino planejado usa React, Vite e Tailwind CSS no frontend e FastAPI no backend. Serviços Python independentes da interface concentram as regras. O backend controla o acesso ao DuckDB e aos arquivos Parquet existentes. A [arquitetura](ARCHITECTURE.md) detalha os limites e as decisões em aberto.

## Etapas

| Fase | Escopo |
| --- | --- |
| 0 — Fundação (atual) | Analisar o legado, inicializar o Git na `main`, reservar diretórios e documentar a estratégia. |
| 1 — Backend (planejada) | Identificar e isolar regras, organizar serviços Python e expor operações via FastAPI. Preservar consultas, gravações e resultados existentes. |
| 2 — Frontend (planejada) | Mapear páginas e perfis do Streamlit, iniciar React com Vite e Tailwind CSS, reproduzir fluxos e integrar a API. |
| 3 — Integração Aether Group (planejada) | Definir identidade visual, padronizar componentes e navegação e preparar a integração ao portfólio. |
| 4 — Validação e estabilização (planejada) | Executar regressão, comparar fluxos e resultados com o legado, revisar dependências e preparar eventual implantação. |

A Fase 0 termina com a estrutura e a documentação versionadas. A implementação funcional começa na Fase 1.
