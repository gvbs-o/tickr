# Análise preliminar do legado

Leitura estática das três árvores locais em `../legacy/`. Foram inspecionados código, configurações e nomes de arquivos. A análise não executou aplicações, SQL ou cargas, nem abriu bases, registros operacionais ou o conteúdo de `.env`. Os caminhos abaixo são relativos a `requests_system/`, salvo indicação em contrário.

## Fatos observados

### Aplicação e navegação

- `requests_system/` estava na branch `feature/pipeline-ingestion`. O script `run_frontend` configura `PYTHONPATH` na raiz e inicia `frontend/app.py` via Streamlit. O login usa `frontend/utils/auth.py` e guarda identidade, perfil e estado da interface em `st.session_state`.
- `frontend/pages/` contém dez páginas para dashboard geral e de supervisão, fila, abertura, detalhe, meus chamados, cadastro e manutenção de usuários, parâmetros administrativos e matrizes de roteamento. `forms/`, `components/`, `views/` e `assets/` concentram formulários, navegação, visualizações e estilos do frontend.
- As telas importam serviços Python diretamente. O carregador usa `st.cache_data` com prazos de 120 e 300 segundos. Há também importação de Streamlit em `backend/database/repo/load_tables.py`.

### Chamados, eventos e consultas

1. `backend/services/chamado_service.py` calcula a sequência diária pelos nomes existentes, gera um identificador e grava um Parquet por chamado em `data/_lake/_req/_raw/`. `chamado_lifecycle_service.py` registra eventos em `_req_events/_raw/` sob o mesmo lago. Há operações de atribuição, mudança de status, comentário, resolução, fechamento, reabertura e avaliação de satisfação.
2. A gravação aciona `data/_db_sys/orchestration/run_pipeline.py`. A função `run_all()` processa bronze (chamados e eventos), prepara matriz de prioridade e rotas, gera silver e atualiza gold. `services/query_loader.py` sob `_db_sys/` executa SQL com DuckDB e grava Parquet via Pandas. `registry/` contém `datasets.json` e `computed_columns.json`.
3. `backend/services/routing_service.py` lê urgência, impacto, criticidade e prioridade, além do mapeamento de categoria e subcategoria para equipe. Em `data/_db_sys/queries/`, `silver/silver_chamados_operacionais.sql` deriva prioridade, indicadores de SLA e `em_aberto`. `gold/gold_fila_atendimento.sql` filtra por `em_aberto` e ordena por `prioridade_ordem` e `data_abertura`, ambas crescentes.
4. `frontend/services/loader.py` e `frontend/repositories/attendance_repository.py` consultam Parquet diretamente com DuckDB. Em `data/_db_sys/outputs/_sys_data/gold/` há dashboard, fila, linha do tempo, opções de formulário, matriz e rotas. `frontend/services/queries/` contém `registry.json` e SQL de indicadores mensais, SLA diário, distribuições e equipes. Também existem `data/requests.parquet` e `frontend/data/requests.parquet`.

### Usuários e integrações

`backend/services/user_service.py` usa o cliente HTTPX de `client.py` com endereço fixo `http://localhost:8000`. Cadastro, listagem e atualização usam `/usuarios/`. A autenticação faz `PUT /usuarios/login`. Depois, `get_user_info()` consulta `db_users` em `backend/database/database_users.duckdb` em modo de leitura. A função `compute_status_cadastro()` retorna `Pendente` se faltar campo obrigatório ou se estiver vazio, e `OK` caso contrário.

As duas árvores irmãs têm `entrypoint.py` e `src/app/main.py`. O início da aplicação FastAPI chama a inicialização dos modelos e a criação de administrador.

| Diretório em `legacy/` | Evidência em `src/database/settings.py` e `src/usuarios/router.py` |
| --- | --- |
| `request-systems-api/` (0.2.0) | SQLAlchemy com Databricks. Inclui atualização por `PUT /usuarios/` e login. |
| `request-systems-api-main/` (0.1.0) | SQLite via aiosqlite em `src/database/data/db.sql`. O roteador inclui login e carece do `PUT /usuarios/` de atualização. |

### Configuração

- `config/path.json` e `config/paths.py` definem caminhos, inclusive `_req_schema/_raw/` para configurações. Há `frontend/.streamlit/config.toml`, `pyproject.toml`, `requirements.txt` e scripts auxiliares como `scripts/seed_lake.py`. Os serviços de eventos e roteamento consultam `APP_ENV` com padrão `prod`.
- A API 0.2.0 declara `DATABRICKS_HOST`, `DATABRICKS_HTTP_PATH`, `DATABRICKS_CATALOG`, `DATABRICKS_SCHEMA` e `DATABRICKS_TOKEN`. Há um `.env` local. Os valores e o ambiente ativo ficaram fora da análise.

## Hipóteses, riscos e pendências

- **Origem dos usuários.** A versão 0.2.0 parece mais compatível com o cliente pela rota de atualização. Confirmar qual versão atende a aplicação e como os perfis locais são sincronizados. Um login aceito pela API pode ficar sem perfil no DuckDB.
- **Dados sensíveis.** `authenticate_user()` imprime o payload com senha. Priorizar a remoção desse registro no legado em tarefa própria e impedir sua reprodução na migração.
- **Consistência.** Duas gravações simultâneas podem escolher a mesma sequência. Uma falha no processamento após gravar o Parquet pode deixar a fila desatualizada e provocar duplicidade na repetição. Verificar concorrência, recuperação e invalidação de cache.
- **Dependências da interface.** Confirmar quais consultas e cópias de `requests.parquet` ainda são usadas. Mapear regras embutidas em páginas, sessão e SQL antes de deslocá-las para serviços.

## Início sugerido da Fase 1

Caracterizar a leitura da fila com dados sintéticos. Incluir chamados abertos e encerrados, empates de prioridade e datas distintas. Registrar as colunas, a ordem e os indicadores de SLA esperados no legado e comparar com o primeiro serviço Python independente de Streamlit antes de expô-lo na API.
