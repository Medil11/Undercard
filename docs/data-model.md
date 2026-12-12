# Data model

Source of truth: [`backend/app/models.py`](../backend/app/models.py), schema managed by Alembic.

```mermaid
erDiagram
    teams ||--o{ players : "current roster"
    teams ||--o{ matches : "team1_id"
    teams ||--o{ matches : "team2_id"
    matches ||--o{ games : "maps of the series"

    teams {
        int id PK "PandaScore id, start.gg ids negated"
        string name
        string acronym
        string image_url
        string source "pandascore | startgg"
        datetime roster_synced_at "rosters refresh on their own clock"
    }
    players {
        int id PK
        int team_id FK
        string name
        string role
        string nationality
        date birthday
    }
    matches {
        int id PK
        string source
        string videogame "indexed"
        string status "indexed"
        string league_name
        string tournament_name
        string tier "s, a, b, c, d"
        datetime scheduled_at "indexed"
        datetime begin_at
        datetime end_at
        int number_of_games
        string match_type "best_of | first_to"
        int team1_id FK
        int team2_id FK
        int team1_score
        int team2_score
        int winner_id
        string stream_url
        datetime updated_at
    }
    games {
        int id PK
        int match_id FK
        int position
        string status
        int winner_id
        int length "seconds"
    }
    sync_status {
        int id PK "single row, id = 1"
        datetime last_success_at
        int last_count
        datetime last_error_at
        string last_error
    }
```

`matches.status`: `not_started`, `running`, `finished`, `canceled`, `postponed`.

Design notes:

- **Idempotent upserts.** Every row keys on the provider's id, so re-running a sync never duplicates data. start.gg ids are stored negated so they cannot collide with PandaScore ids.
- **Skip unchanged rows.** The ingestion keeps a fingerprint of what it last wrote (`ingestion/store.py`) and skips rows that did not change, which keeps database egress low on a free tier.
- **Retention.** Matches older than 30 days are deleted on each cycle (`purge_old`).
- **Observability.** `sync_status` records the last success and the last error; `GET /health/sync` exposes it.
