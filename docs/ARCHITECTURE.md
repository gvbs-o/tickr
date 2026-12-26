# Arquitetura planejada

Na Fase 0 há apenas diretórios reservados. As responsabilidades abaixo orientam a implementação futura.

| Responsabilidade | Limite planejado |
| --- | --- |
| Interface em `frontend/` | React com Vite e Tailwind CSS para páginas, navegação, formulários e estado de apresentação. Acesso aos dados somente pela API. |
| API em `backend/` | FastAPI para validar entradas, chamar serviços e traduzir resultados em respostas HTTP. |
| Negócio em `backend/` | Serviços Python independentes de Streamlit, React e objetos HTTP. Preservar as regras de prioridade, atendimento e SLA, inclusive as expressas em SQL. |
| Dados em `backend/` | Concentrar consultas DuckDB, leitura e gravação de Parquet e atualização dos conjuntos derivados. Manter caminhos e configurações fora da interface. |

## Decisões e limites

- Manter a organização simples em um repositório Git, com documentação Markdown. Criar módulos internos conforme os fluxos implementados exigirem.
- Preservar inicialmente o DuckDB e os formatos atuais. Antes de avaliar substituições, verificar concorrência, consistência após falhas, custo do reprocessamento e equivalência das consultas.
- Confirmar a origem dos perfis e a versão da API de usuários antes de definir autenticação. As variantes encontradas estão descritas na [análise](LEGACY_ANALYSIS.md).
- Adiar infraestrutura e hospedagem. A padronização visual com a Aether Group está prevista para a Fase 3.
