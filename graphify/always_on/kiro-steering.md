---
inclusion: always
---

graphify: Project knowledge graph lives in `graphify-out/`. Codebase, architecture, or dependency question + `graphify-out/graph.json` exists → run `graphify query "<question>"` first (or `graphify path "<A>" "<B>"` / `graphify explain "<concept>"`). These return a scoped subgraph, usually much smaller than `GRAPH_REPORT.md` or raw grep output. Read `GRAPH_REPORT.md` only for broad architecture review, or when those commands do not surface enough context.
