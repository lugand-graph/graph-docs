# ADR-003 — Quarkus como Backend API

**Status:** Aceito  
**Data:** 2026-04-18  
**Contexto:** graph workspace

---

## Contexto

O projeto necessita de uma API que conecte Neo4j ao frontend, exponha
endpoints REST e GraphQL, e suporte atualizações em tempo real via WebSocket.

## Decisão

Utilizar **Quarkus 3.x com Java 21** como framework de backend.

## Motivação

- Driver oficial `quarkus-neo4j` com integração nativa
- Suporte a WebSockets reativos via `quarkus-websockets-next` (Mutiny)
- `quarkus-smallrye-graphql` para API GraphQL — adequado para queries flexíveis de grafo
- Hot reload nativo em dev (`quarkus dev`) — ciclo de desenvolvimento rápido
- Build nativo (GraalVM) disponível para produção

## Consequências

**Positivas:**
- Stack unificado Java 21 com records, sealed classes e pattern matching
- GraphQL + REST expostos simultaneamente
- Preparado para containerização com Dockerfile gerado automaticamente

**Negativas:**
- Curva de aprendizado do modelo reativo (Mutiny) para streams de grafo

## Estado de Implementação (2026-04-18)

**Funcionando:**
- `GET /api/graph` — retorna todos os nós e arestas do Neo4j (MATCH (n) LIMIT 500)
- `GET /api/graph/nodes` e `/api/graph/edges` — endpoints separados
- CORS configurado via `CorsFilter` (`ContainerResponseFilter`) — responde a `Origin: http://localhost:5173`

**Pendente:**
- `graphql/` — pacote vazio, SmallRye GraphQL sem schema (`SRGQL010000`)
- `websocket/` — pacote vazio, sem implementação de WebSocket ativo
- Sem paginação/filtros nos endpoints REST

**Config ajustada:**
- `quarkus.neo4j.devservices.enabled: false` — evita conflito com Neo4j local
- CORS via filtro Java (`CorsFilter.java`) em vez de configuração YAML (chave `quarkus.http.cors` não reconhecida em 3.34.5 sem extensão específica)
