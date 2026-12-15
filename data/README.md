# Local data (not versioned)

The notebook downloads everything it needs from API-Football into the Drive cache (`Sistema_Rankings_Brasileirao/api`).
A few optional analyses read local files from `Sistema_Rankings_Brasileirao/dados/`:

| File | Used by | Columns |
|---|---|---|
| `sofascore_xg.csv` | 11.12 finishing post | `time, jogador, xg` |
| `sofascore_auditoria_2026_v5.csv` | 11.10 cross-source audit | per-player season totals |
| `gols_evitados_manual.csv` | 5.1 goalkeepers, when the API has not released the data yet | `fixture_id, equipe_id, gols_evitados, fonte` |

Third-party data (API-Football, SofaScore) is not redistributed in this repository.
