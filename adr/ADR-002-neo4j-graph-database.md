# ADR-002 — Neo4j como Banco de Grafos Principal

**Status:** Aceito  
**Data:** 2026-04-18  
**Contexto:** graph workspace

---

## Contexto

O projeto requer armazenamento e traversal eficiente de grafos dinâmicos
com nós de contextos heterogêneos e relacionamentos tipados.

## Decisão

Utilizar **Neo4j 5 Community** como banco de grafos principal, com os plugins
**APOC** e **Graph Data Science (GDS)**.

## Motivação

- Schema-less: nós e arestas recebem propriedades dinâmicas sem migração
- Cypher: linguagem declarativa otimizada para traversal de grafos
- GDS: algoritmos nativos (PageRank, Louvain, Node Similarity) para inferência
- APOC: triggers para propagação de inferências automáticas
- Driver oficial para Quarkus (`quarkus-neo4j`)

## Consequências

**Positivas:**
- Performance de traversal O(n) por relacionamento (vs. O(n²) em SQL com JOIN)
- Grafo dinâmico: novos labels e tipos de relação sem downtime
- Vector index nativo (Neo4j 5.x) para similaridade semântica futura

**Negativas:**
- Dados relacionais (usuários, auditoria) ficam no PostgreSQL — dois bancos
- Community Edition não tem clustering nativo (Enterprise para produção)

## Complemento

PostgreSQL é mantido para metadados, auditoria e dados relacionais.
Os dois bancos são complementares, não concorrentes.

## Notas de Operação (2026-04-18)

- Neo4j 5.26 rodando via Docker com APOC + GDS. Plugins provisionados em runtime pelo entrypoint oficial.
- Bug identificado e corrigido: `NEO4J_server_memory_pagecache__size` (double underscore) gerava `server.memory.pagecache_size` inválido no Neo4j 5.x. Config correta: `NEO4J_server_memory_pagecache_size`.
- GDS é baixado da internet no primeiro boot — requer conectividade. Volume `neo4j_data` persiste plugins entre restarts.
- `quarkus.neo4j.devservices.enabled: false` configurado para evitar conflito com Dev Services do Quarkus.
