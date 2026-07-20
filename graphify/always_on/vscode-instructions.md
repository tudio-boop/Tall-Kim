## graphify

Any question about this repo's architecture, structure, components, or how to add/modify/find code
+ `graphify-out/graph.json` exists → first action is `graphify query "<question>"`. Relationship
question → `graphify path "<A>" "<B>"`. Focused-concept question → `graphify explain "<concept>"`.
These return a scoped subgraph, usually much smaller than the full report or raw grep output.

Triggers: "how do I…", "where is…", "what does … do", "add/modify a <component>",
"explain the architecture", or anything that depends on how files or classes relate.

`graphify-out/wiki/index.md` exists → use it for broad navigation. Read `graphify-out/GRAPH_REPORT.md`
only for broad architecture review, or when query/path/explain do not surface enough context. Read
source files only when (a) modifying/debugging specific code, (b) the graph lacks needed detail, or
(c) the graph is missing or stale.

Type `/graphify` in Copilot Chat to build or update the graph.
