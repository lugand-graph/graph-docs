# ADR-001 — Three.js Puro para Visualização do Grafo

**Status:** Aceito  
**Data:** 2026-04-18  
**Contexto:** graph workspace

---

## Contexto

O projeto necessita de uma camada de visualização web 3D para o grafo dinâmico.
Existem bibliotecas de alto nível (react-force-graph, Cytoscape.js, vis-network)
que abstraem a renderização sobre Three.js ou Canvas.

## Decisão

Utilizar **Three.js diretamente com TypeScript**, sem bibliotecas intermediárias
de visualização de grafos.

## Motivação

- Controle total sobre o pipeline de renderização (geometria, materiais, câmera)
- Sem dependência de bibliotecas que podem introduzir breaking changes ou
  opiniões sobre layout e interação
- Arquitetura extensível: `GraphEngine` (motor) é separado de `GraphRenderer`
  (lógica de grafo), permitindo trocar algoritmos de layout de forma independente
- Alinhado com a diretriz de manter o stack dentro do escopo definido

## Consequências

**Positivas:**
- Controle total sobre performance e renderização
- Preparado para adotar WebGPU no futuro
- Layout algorithms implementados nativamente (force-directed, hierárquico, etc.)

**Negativas:**
- Mais código a manter vs. bibliotecas prontas
- Interatividade avançada (hover labels, tooltips, click) requer implementação
  manual via Raycasting

## Alternativas consideradas

| Opção | Motivo da rejeição |
|---|---|
| react-force-graph | Dependência externa fora do escopo definido |
| Cytoscape.js | Canvas 2D, sem suporte 3D nativo |
| vis-network | Pouca flexibilidade arquitetural |

## Estado de Implementação (2026-04-18)

**Funcionando:**
- `GraphEngine` — motor Three.js com cena, câmera, renderer, `OrbitControls` e loop de animação
- `GraphRenderer` — recebe `GraphData` (nós + arestas) e renderiza com layout Fruchterman-Reingold force-directed
- `graphApi.ts` — `fetchGraph()` consulta `GET /api/graph`; fallback para grafo de demo se API offline
- Fluxo completo: Neo4j → Quarkus REST → Vite/TS → Three.js — **verificado e funcionando**

**Pendente:**
- Raycasting para hover/click em nós
- Labels 3D (`TextGeometry` ou sprites)
- Navegabilidade: zoom-to-node, seleção, filtros por label/contexto
