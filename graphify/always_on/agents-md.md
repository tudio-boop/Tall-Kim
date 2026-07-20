## graphify

Project has knowledge graph at graphify-out/: god nodes, community structure, cross-file relationships.

User types `/graphify` → invoke `skill` tool with `skill: "graphify"` first, before anything else.

Rules:
- Codebase question + graphify-out/graph.json exists → run `graphify query "<question>"` first. Relationships → `graphify path "<A>" "<B>"`. Focused concept → `graphify explain "<concept>"`. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files expected after hooks or incremental updates; not a reason to skip graphify. Skip only if task is about stale or incorrect graph output, or user explicitly says not to use it.
- graphify-out/wiki/index.md exists → use it for broad navigation, not raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review, or when query/path/explain do not surface enough context.
- After modifying code → run `graphify update .` to keep the graph current (AST-only, no API cost).
