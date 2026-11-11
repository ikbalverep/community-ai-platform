
# System Architecture

## High-Level Architecture

```mermaid
flowchart TB

    U["Web / Mobile / PWA"] --> UI["Frontend & Design System"]

    UI --> API["API Gateway"]

    API --> AUTH["Identity & Permissions"]

    API --> CORE["Platform Core"]

    CORE --> SOCIAL["Social Network"]
    CORE --> MEDIA["Media Explorer"]
    CORE --> SEARCH["Universal Search"]
    CORE --> COMMUNITY["Communities"]
    CORE --> STUDIO["AI Media Studio"]

    SOCIAL --> DATA["Unified Data Layer"]
    MEDIA --> DATA
    SEARCH --> DATA
    COMMUNITY --> DATA

    CORE --> AI["Central AI Engine"]

    AI --> REG["Capability Registry"]
    REG --> MODELS["Open Models / External APIs"]

    AI --> WORK["Background Workers"]

    WORK --> ANALYSIS["Media Intelligence"]
    WORK --> REC["Recommendation Engine"]
    WORK --> SAFETY["Safety & Moderation"]
    WORK --> TREND["Trend Intelligence"]

    DATA --> DB["PostgreSQL + pgvector"]
    DATA --> STORAGE["Object Storage"]
    DATA --> BACKUP["Backup & Archive"]

    AI --> OBS["Monitoring & Evaluation"]
    CORE --> OBS
```
