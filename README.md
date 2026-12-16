# Fluig AI - pipelines SQL da Carol

Repositorio lido pelo Carol App (App Config -> Git connection). O manifesto e o
`pipelines.json`; cada `processScript` aponta para um `.csql` desta pasta.

| Pipeline | Script | Data model | Agenda (America/Sao_Paulo) |
|---|---|---|---|
| `datagarden_pipeline` | `datagarden.csql` | `agentcxfluig` (artigos KCS do Fluig) | diario 03:00 |
| `datagarden_tickets_pipeline` | `datagarden_tickets.csql` | `agentcxfluigtickets` (tickets Fluig resolvidos, 2 anos) | diario 04:00 |

Fontes (Data Share, projeto `carol-d1ded668ce5c49e3b6b4`):
- `shd_totvs_engenhariacorporativa_baseartigoszendeskkcs.artigos`
- `shd_totvs_engenhariacorporativa_basededadosdozendesk.zendesk_gold_tickets`, `_comments`, `_customfields`

Para alterar um pipeline: edite o `.csql`/`pipelines.json`, faca commit e push nesta
branch e gere um novo Release do Carol App.

Copia de trabalho e documentacao detalhada: projeto `fluig-ai-support`, pasta `carol/`
e `docs/carol-tickets.md`.
