# Arquitetura planejada

Na Fase 0 há apenas diretórios reservados. As responsabilidades abaixo orientam a implementação futura.

| Responsabilidade | Limite planejado |
| --- | --- |
| Interface em `frontend/` | React com Vite e Tailwind CSS para páginas, navegação, formulários e estado de apresentação. Acesso aos dados somente pela API. |
| API em `backend/` | FastAPI para validar entradas, chamar serviços e traduzir resultados em respostas HTTP. |
| Negócio em `backend/` | Serviços Python independentes da interface e do protocolo HTTP. Definir regras de atendimento, prioridade e SLA a partir das jornadas validadas. |
| Dados em `backend/` | PostgreSQL como banco único para todos os dados do produto, incluindo usuários, perfis, chamados, histórico, configurações e consultas analíticas. |

## Melhorias propostas para a reescrita

- **Abertura consistente.** Gerar o protocolo no banco com restrição de unicidade. Gravar chamado e evento inicial na mesma transação. Prever identificação de tentativas repetidas para evitar duplicações após falhas de comunicação.
- **Fila atualizada.** Consultar os registros confirmados no PostgreSQL diretamente pelo backend, eliminando a dependência de regenerar arquivos após cada alteração.
- **Atendimento concorrente.** Validar a disponibilidade do chamado na própria atualização de atribuição e comunicar conflitos ao atendente.
- **Identidade.** Centralizar os perfis no PostgreSQL e excluir senhas e tokens dos registros de aplicação. O mecanismo de autenticação segue em aberto.

## Limites

O novo sistema será implementado do zero. As variantes de API, o DuckDB e o processamento de Parquet descritos na [análise](LEGACY_ANALYSIS.md) pertencem ao legado. A nova aplicação deve funcionar independentemente desses componentes.

Criar módulos conforme as jornadas exigirem. Infraestrutura e hospedagem permanecem em aberto. A padronização visual com a Aether Group está prevista para a Fase 3.
