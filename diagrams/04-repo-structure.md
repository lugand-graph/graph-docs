# Diagrama 04 — Estrutura de Repositórios

## Layout Flat (5 repos independentes)

```mermaid
graph TD
    ORG["🏢 github.com/lugand-graph"]

    WS["📦 graph-workspace\nConfigura o workspace,\ndocker-compose, .env,\nsetup.sh, MCP"]
    INFRA["📦 graph-infrastructure\nSeeds Neo4j,\nextensões PostgreSQL,\nseed-neo4j.sh"]
    DOCS["📦 graph-docs\nADRs, diagramas,\ndecisões de arquitetura"]
    API["📦 graph-api\nQuarkus 3 + Java 21\nREST / GraphQL / WebSocket\nFlyway migrations"]
    VIEWER["📦 graph-viewer\nThree.js + TypeScript\nVite — Visualização 3D"]

    ORG --> WS
    ORG --> INFRA
    ORG --> DOCS
    ORG --> API
    ORG --> VIEWER

    WS -- "docker-compose monta volumes de" --> INFRA
    WS -- "setup.sh clona" --> INFRA
    WS -- "setup.sh clona" --> DOCS
    WS -- "setup.sh clona" --> API
    WS -- "setup.sh clona" --> VIEWER
    API -- "Flyway gerencia schema de" --> INFRA
```

## Estrutura de Pastas no Disco

```
repos/graph/                  ← pasta raiz (clonada pela convenção)
├── graph-workspace/          ← clone este primeiro
│   ├── .env.example          ← copiar para .env
│   ├── docker-compose.yml    ← Neo4j + PostgreSQL
│   ├── setup.sh              ← instala tudo automaticamente
│   ├── graph.code-workspace  ← abrir no VS Code
│   └── .vscode/
│       ├── mcp.json          ← MCP servers (Neo4j, PG, GitHub)
│       ├── settings.json     ← (gitignored — tem credenciais)
│       └── settings.json.example
├── graph-infrastructure/
│   ├── neo4j/seeds/          ← 02-seed.cypher
│   ├── postgres/init/        ← 01-schema.sql (extensões only)
│   └── seed-neo4j.sh
├── graph-docs/
│   ├── adr/                  ← ADR-001, ADR-002, ADR-003
│   └── diagrams/             ← diagramas Mermaid (este arquivo)
├── graph-api/
│   ├── src/main/java/com/graph/
│   │   ├── model/            ← GraphData, GraphNode, GraphEdge
│   │   ├── repository/       ← GraphRepository (Cypher)
│   │   └── resource/         ← GraphResource (REST), CorsFilter
│   └── src/main/resources/
│       ├── application.yml
│       └── db/migration/     ← V1__schema_base.sql
└── graph-viewer/
    └── src/
        ├── api/graphApi.ts
        ├── engine/GraphEngine.ts
        └── graph/
            ├── GraphRenderer.ts
            └── types.ts
```
