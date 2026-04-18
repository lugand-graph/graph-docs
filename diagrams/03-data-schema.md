# Diagrama 03 — Schema de Dados

## Neo4j — Modelo de Grafo

```mermaid
graph LR
    subgraph "Labels de Nós"
        CONCEPT["🔵 :Concept\n───────────\nid: UUID\nname: String\ndescription: String\ncreatedAt: DateTime"]
        CONTEXT["🟢 :Context\n───────────\nid: UUID\nname: String\ntype: String\ncreatedAt: DateTime"]
        NODE["🔴 :Node\n───────────\nid: UUID\nname: String\ntype: String\nversion: String"]
    end

    subgraph "Relacionamentos"
        CONCEPT -- "BELONGS_TO" --> CONTEXT
        NODE -- "IMPLEMENTS" --> CONCEPT
        NODE -- "USES" --> NODE
        NODE -- "POWERS" --> CONCEPT
        NODE -- "BUNDLES" --> NODE
        NODE -- "CONNECTS" --> NODE
        CONCEPT -- "DERIVED_FROM" --> CONCEPT
        CONCEPT -- "APPLIES" --> CONTEXT
        NODE -- "COMMUNICATES_WITH" --> NODE
    end
```

## PostgreSQL — Schema Relacional

```mermaid
erDiagram
    CONTEXTS {
        uuid id PK
        varchar name UK
        text description
        timestamptz created_at
        timestamptz updated_at
    }

    EVENTS {
        uuid id PK
        varchar event_type
        varchar entity_type
        varchar entity_id
        varchar actor
        jsonb payload
        timestamptz occurred_at
        date partition_key
    }

    FLYWAY_SCHEMA_HISTORY {
        int installed_rank PK
        varchar version
        varchar description
        varchar type
        varchar script
        int checksum
        varchar installed_by
        timestamptz installed_on
        int execution_time
        bool success
    }
```

## Particionamento da tabela `events`

```mermaid
graph TD
    EVENTS["events (partitioned)\nPARTITION BY RANGE (partition_key)"]
    Q1["events_2026_q1\n2026-01-01 → 2026-04-01"]
    Q2["events_2026_q2\n2026-04-01 → 2026-07-01"]
    Q3["events_2026_q3\n2026-07-01 → 2026-10-01"]
    EVENTS --> Q1
    EVENTS --> Q2
    EVENTS --> Q3

    style Q2 fill:#2d5a27,color:#fff
    Note["⚠️ Criar partição Q3 antes de julho 2026"]
    Q3 -.-> Note
```

> **Nota:** A partição `events_2026_q3` precisa ser criada antes de julho de 2026.  
> Adicionar migration `V2__events_2026_q3.sql` em `graph-api/src/main/resources/db/migration/`.
