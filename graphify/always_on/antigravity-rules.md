---
trigger: always_on
description: Consult the graphify knowledge graph at graphify-out/ for codebase and architecture questions.
---

## graphify

Project has graphify knowledge graph at graphify-out/.

Rules:
- Codebase or architecture question + `graphify-out/graph.json` exists → run `graphify query "<question>"` (CLI) or `query_graph` (MCP) first. Relationships → `graphify path "<A>" "<B>"` / `shortest_path`. Focused concept → `graphify explain "<concept>"` / `get_node`. These return a scoped subgraph, usually much smaller than `GRAPH_REPORT.md` or raw grep output.
- graphify-out/wiki/index.md exists → navigate it, not raw files
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review, or when query/path/explain do not surface enough context
- After modifying code files this session → run `graphify update .` to keep the graph current (AST-only, no API cost)
