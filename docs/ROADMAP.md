# Tickr — roteiro diário

Primeiro ciclo previsto de 26/12/2026 a 10/01/2027, todos os dias no horário de Brasília. A meta é percorrer a jornada de abertura até a fila e a atribuição, com dados sintéticos. As datas são alvos de trabalho. A entrega depende das validações e revisões.

| ID | Data prevista | Tema e critério de aceite | Depende de | Estado |
| --- | --- | --- | --- | --- |
| T01 | 26/12 | Solicitante — mapear abertura e acompanhamento, campos mínimos, visibilidade e tentativas repetidas. Registrar [cenários de aceite](SPEC.md#t01--jornada-proposta-do-solicitante). | — | Integrado |
| T02 | 27/12 | Atendimento — desenhar fila, atribuição e estados do chamado, incluindo conflitos entre atendentes. | — | Planejado |
| T03 | 28/12 | Supervisão — propor indicadores, regras de prazo e exemplos de cálculo. Destacar decisões de negócio pendentes. | — | Planejado |
| T04 | 29/12 | Contrato da primeira jornada — consolidar campos, erros, permissões e resultados esperados da abertura até a fila. | T01, T02 | Planejado |
| T05A | 30/12 | PostgreSQL — revisar o modelo de chamados, autores, responsáveis e histórico. Distinguir protocolo único de identificação de uma tentativa repetida. | T04 | Planejado |
| T05B | 31/12 | PostgreSQL — aplicar a migração inicial em base descartável, recriar do zero e comparar tabelas e restrições. | T05A | Planejado |
| T05C | 01/01 | PostgreSQL — testar inserções simultâneas com o mesmo protocolo e referências inválidas. Comprovar que apenas uma inserção concorrente persiste e que o banco rejeita vínculos inválidos. Registrar evidências no PR. | T05B | Planejado |
| T06 | 02/01 | Backend — iniciar FastAPI com configuração por ambiente e conexão de teste ao PostgreSQL. Verificar que segredos ficam fora dos logs. | T05C | Planejado |
| T07 | 03/01 | Abertura — implementar criação transacional com evento inicial. Testar rollback, concorrência e repetição após falha de comunicação. | T06 | Planejado |
| T10 | 04/01 | Primeira entrega de frontend — implementar a estrutura do [dashboard do Tickr no Figma](https://www.figma.com/design/xIcppQHY0k32S9tsbwBLL8/Tickr?node-id=3-5) em React, Vite e Tailwind. Validar o build e comparar a tela com os frames de referência. | T04 | Planejado |
| T08 | 05/01 | Fila — consultar chamados confirmados com ordenação estável e escopo de acesso validado. Conferir entrada após abertura. | T07 | Planejado |
| T09 | 06/01 | Atribuição — garantir que apenas um atendente assuma o chamado em disputa e registrar a transição no histórico. | T08 | Planejado |
| T11 | 07/01 | Abertura na interface — integrar formulário, erros, prevenção de envio duplicado e confirmação do protocolo. | T07, T10 | Planejado |
| T12 | 08/01 | Fila na interface — integrar consulta e atribuição, cobrindo carregamento, fila vazia e conflito. | T09, T10 | Planejado |
| T13 | 09/01 | Aether Group — revisar consistência visual, navegação por teclado, foco e mensagens nas duas telas. | T11, T12 | Planejado |
| T14 | 10/01 | Regressão — validar abertura, fila e disputa de atribuição com dados sintéticos. Documentar lacunas e propor o próximo ciclo. | T03, T13 | Planejado |

Referência do T10 — instância `3:5`, Visão geral, aba Resumo, 1512 × 982 px. Reproduzir a navegação lateral (Análises, Operação e Administração), a ação “Novo chamado”, filtros de equipe e período, três abas, quatro indicadores, gráfico de linhas de abertos e resolvidos, rosca por categoria e tabela de chamados recentes. Usar dados sintéticos para a apresentação. A [sessão de captura](https://app.devin.ai/sessions/57868d94f7ab447aa20bc19a25816f4a) contém o PNG individual para comparação.

Para T10, consultar o design ou os frames exportados antes de implementar. Registrar no PR os frames utilizados, as capturas da implementação e eventuais diferenças. Se faltar acesso à referência, registrar o bloqueio. T11 e T12 devem reutilizar a estrutura validada.

## Preparação do T05

Antes de 30/12, verificar na VM da automação a leitura de `development`, a consulta de PRs e a permissão de push em branch de trabalho. Confirmar que é possível criar, consultar e remover uma base PostgreSQL descartável com dados sintéticos. Registrar bloqueios no histórico. O teste de repetição após perda de comunicação pela API fica no T07.

## Como retomar

1. Consultar `development`, [especificação](SPEC.md), [arquitetura](ARCHITECTURE.md), [instruções](../AGENTS.md) e PRs do Tickr pelo ID. Usar a data de São Paulo. Conferir o que já foi integrado e o que aguarda revisão.
2. Trabalhar em um tema por dia. Priorizar correções de PRs com falhas e depois o item vencido mais antigo com dependências integradas. Em caso de bloqueio, seguir para o próximo item elegível até a data de hoje. Manter as datas originais para comparar previsão e execução.
3. Criar a branch do item a partir de `development` e abrir o PR com destino a `development`. Reutilizar a branch e o PR quando existirem. Identificar o PR com o ID no título. Atualizar a documentação na mesma tarefa e registrar evidências. O PR em revisão representa o trabalho pendente. A conclusão só vale quando a entrega validada estiver em `development`.
4. Se faltar decisão de produto, registrar a pergunta e o impacto. Não presumir permissões, autenticação, importação de dados ou implantação. Se não houver trabalho elegível, informar o motivo na sessão. Depois de 10/01, retomar atrasos pelo mesmo critério e aguardar novos itens aprovados quando a lista terminar.

## Histórico de execução

Adicionar uma linha por avanço ou bloqueio relevante no PR correspondente. Preservar as anteriores. Registrar a data real, o ID, o resultado, a evidência (PR ou commit), as validações e o próximo passo. Enquanto o PR estiver aberto, consultar também os [PRs em andamento](https://github.com/gvbs-o/tickr/pulls).

| Data real | ID | Resultado | Evidência e validações | Próximo passo |
| --- | --- | --- | --- | --- |
| 26/12/2026 | T01 | Jornada proposta para revisão | [848d119](https://github.com/gvbs-o/tickr/commit/848d1190ce9174b847f3681accfa7208f6cafb56) — revisão documental de sete cenários | Validar campos e visibilidade em T04 após T02. |
| 26/12/2026 | T01 | Integrado em `development` na criação da branch | [PR #1](https://github.com/gvbs-o/tickr/pull/1) — revisão aprovada | Retomar T02. |
