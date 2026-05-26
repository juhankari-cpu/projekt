```mermaid
flowchart LR
    I[Reddit r/Eesti JSON API] --> B[Python ingest script]
    H[Cron scheduler] --> B
    B --> C[(PostgreSQL staging)]
    C --> D[Data cleaning & feature engineering]
    D --> E[(PostgreSQL mart)]
    E --> F[FastAPI endpoint]
    E --> G["Dashboard (e.g., Streamlit)"]
```
