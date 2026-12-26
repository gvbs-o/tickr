# Especificação do Tickr

O Tickr é o produto de gestão de chamados da Aether Group. O objetivo é reescrever a aplicação do zero, modernizar a stack e melhorar a experiência de quem solicita, atende e acompanha chamados.

A [análise do legado](LEGACY_ANALYSIS.md) descreve o sistema em Streamlit, Python, DuckDB e Parquet. Suas telas, consultas, regras e integrações servem como referências. Cada jornada terá critérios de aceite próprios, sem obrigação de reproduzir o comportamento antigo.

## Jornadas candidatas para validação

| Participante | Necessidade | Melhoria proposta |
| --- | --- | --- |
| Solicitante | Abrir e acompanhar um chamado | Receber um protocolo único e consultar o andamento pelo histórico. |
| Atendente | Localizar, assumir e resolver chamados | Ver a fila atualizada após cada operação e evitar atribuições simultâneas conflitantes. |
| Supervisão | Acompanhar demanda e prazos | Consultar indicadores calculados sobre os mesmos dados da fila. |

## T01 — Jornada proposta do solicitante

1. Em **Novo chamado**, informar título, descrição e categoria. A proposta usa a identidade do solicitante fornecida pelo sistema. A definição de autenticação fica em aberto.
2. Revisar e enviar. Enquanto aguarda a resposta, manter o formulário preenchido e bloquear novos cliques no envio.
3. Receber protocolo e estado inicial **Aberto** após a confirmação da gravação do chamado e do primeiro evento. A partir daí, o chamado deve aparecer na fila correspondente.
4. Em **Meus chamados**, localizar o protocolo e abrir o detalhe para consultar estado, data de abertura e histórico público em ordem cronológica.

### Cenários de aceite propostos

| Situação | Resultado esperado |
| --- | --- |
| Título ou descrição em branco, inclusive só com espaços, ou categoria ausente | Indicar cada campo inválido e preservar o preenchimento. Nenhum chamado entra na fila. |
| Envio válido | Um protocolo único identifica o mesmo chamado na confirmação, na lista, no detalhe e na fila. O histórico começa com uma abertura. |
| Clique duplo ou resposta perdida após gravação | A nova tentativa do mesmo envio recupera o protocolo original, com uma única abertura e uma única entrada na fila. |
| A resposta se perde e um atendente assume o chamado antes da nova tentativa | O reenvio recupera o protocolo original e preserva o responsável, o estado atual e o histórico. Não gera outra abertura nem devolve o chamado à fila de disponíveis. |
| Falha antes de confirmar a gravação | Nenhum registro parcial fica visível. Permitir tentar novamente com os dados preenchidos. |
| Novo envio intencional com conteúdo idêntico | Gerar outro protocolo. A repetição é identificada pela tentativa de envio, não pelo texto. |
| Mudança de estado com anotação interna | Atualizar o estado e o histórico público do solicitante sem expor a anotação interna. |
| Outro solicitante tenta acessar o protocolo pela lista ou pelo endereço direto | Na proposta de visibilidade individual, ocultar os dados e o histórico de terceiros em ambos os acessos. |

### Decisões para T04

Validar se a categoria é obrigatória, se há abertura em nome de terceiros e se a visibilidade pode abranger a equipe do solicitante. Conciliar o estado inicial e as transições públicas com T02 antes de fechar o contrato da API.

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
