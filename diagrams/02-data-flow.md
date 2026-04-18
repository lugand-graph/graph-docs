# Diagrama 02 — Fluxo de Dados

```mermaid
sequenceDiagram
    participant DEV as Desenvolvedor
    participant VIEWER as graph-viewer<br/>:5173
    participant API as graph-api<br/>:8080
    participant NEO as Neo4j<br/>:7687
    participant PG as PostgreSQL<br/>:5433

    DEV->>VIEWER: Abre http://localhost:5173

    VIEWER->>API: GET /api/graph
    API->>NEO: MATCH (n) OPTIONAL MATCH (n)-[r]->(m)<br/>RETURN n, r, m LIMIT 500
    NEO-->>API: nós + arestas
    API-->>VIEWER: { nodes: [...], edges: [...] }

    Note over VIEWER: GraphEngine inicializa cena Three.js<br/>GraphRenderer aplica force-layout<br/>(Fruchterman-Reingold, 80 iterações)
    VIEWER->>VIEWER: Renderiza grafo 3D

    Note over VIEWER: Fallback automático se API offline:<br/>grafo demo embutido

    DEV->>API: POST /api/graph/nodes<br/>{ "id": "...", "label": "Concept", "name": "..." }
    API->>NEO: CREATE (n:Concept { ... })
    NEO-->>API: node created
    API-->>DEV: 201 Created

    Note over API,PG: Flyway aplica migrations<br/>ao iniciar (migrate-at-start: true)
    API->>PG: V1__schema_base.sql<br/>CREATE SCHEMA graph_meta<br/>CREATE TABLE events PARTITION BY RANGE
```

## Fluxo de Seed (Desenvolvimento)

```mermaid
sequenceDiagram
    participant DEV as Desenvolvedor
    participant SH as seed-neo4j.sh
    participant NEO as Neo4j<br/>:7687

    DEV->>SH: bash seed-neo4j.sh
    SH->>NEO: Verifica container running
    SH->>NEO: cypher-shell health check (retry)
    SH->>NEO: MATCH (n) DETACH DELETE n<br/>(limpa grafo existente)
    SH->>NEO: CREATE 5 Concept nodes<br/>CREATE 3 Context nodes<br/>CREATE 7 Node nodes (tech stack)
    SH->>NEO: CREATE 16 relacionamentos<br/>BELONGS_TO, POWERS, USES, etc.
    NEO-->>SH: ✓ 15 nós, 16 arestas
    SH-->>DEV: Seed concluído ✓
```
