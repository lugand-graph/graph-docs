# Diagrama 01 — Visão Geral da Arquitetura

```mermaid
graph TB
    subgraph "graph-viewer (Three.js + Vite)"
        UI["🖥️ Visualização 3D\n(Three.js + OrbitControls)"]
        GE["GraphEngine\n(cena, câmera, renderer)"]
        GR["GraphRenderer\n(nós, arestas, force-layout)"]
        API_CLIENT["graphApi.ts\nfetchGraph()"]
        UI --> GE --> GR
        GE --> API_CLIENT
    end

    subgraph "graph-api (Quarkus 3 + Java 21)"
        REST["REST\nGET /api/graph\nPOST /api/graph/nodes\nPOST /api/graph/edges"]
        GQL["GraphQL\n/q/graphql-ui\n⚠️ sem schema ainda"]
        WS["WebSocket\n/ws/graph\n⚠️ não implementado"]
        REPO["GraphRepository\n(Cypher queries)"]
        CORS["CorsFilter\n(ContainerResponseFilter)"]
        FW["Flyway\n(migrations PostgreSQL)"]
        REST --> REPO
        GQL --> REPO
        CORS --> REST
        REST --> FW
    end

    subgraph "graph-infrastructure (Docker)"
        NEO4J[("Neo4j 5.26\nCommunity\n:7474 :7687\nAPOC + GDS")]
        PG[("PostgreSQL 16\n:5433\ngraph_meta schema\naudit events")]
    end

    API_CLIENT -- "HTTP :8080" --> REST
    REPO -- "Bolt :7687" --> NEO4J
    FW -- "JDBC :5433" --> PG

    style UI fill:#1a1a2e,color:#e0e0ff
    style NEO4J fill:#008CC1,color:#fff
    style PG fill:#336791,color:#fff
```

## Componentes

| Componente | Tecnologia | Porta | Estado |
|---|---|---|---|
| Graph Viewer | Three.js 0.184 / Vite 8 / TypeScript | 5173 | ✅ Funcionando |
| Graph API | Quarkus 3.34.5 / Java 21 | 8080 | ✅ Funcionando |
| Neo4j | 5.26 Community + APOC + GDS | 7474, 7687 | ✅ Funcionando |
| PostgreSQL | 16 Alpine | 5433 | ✅ Funcionando |
