---
name: lotl-detailed-sketch
description: Publish a detailed LOTL design for an approved outline or scoped plan.
---

# LOTL Detailed Sketch

Use the referenced outline, or the only clear outline in the conversation. If there are several plausible outlines, ask which to expand. Carry forward the planned paths and responsibilities. Add source-free synthetic objects in their owning files, with meaningful function parameters and returns, fields, types, and connections. Use the document's chromatic categories. Keep observed definitions as exact anchors and label planned behavior as proposed. Publish a new sketch with a fresh identity even when the outline already has a published ID. The current connector does not load published sketch contents by ID, so use the outline already in context or supplied by the user.

Draw dependencies **provider → consumer** at both file and definition level. If `main()` calls `load()`, `source` is `load()` and `target` is `main()`. The same rule applies to imports, types and values. Before submitting, check that “`target` depends on `source`” holds for every link, including links inherited from the outline.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

Keep `documents`, `relationships` and `changes` as maps keyed by local ID. A proposed file entry looks like `"orders":{"logical_path":"orders.py","language":"python"}`. Use notes for responsibilities.

When graph context advertises `synthetic_containment`, give every nested proposed definition a `parent` equal to the enclosing object's local ID. For a class keyed `manager`, put `"parent":"manager"` on each constructor and method, including static methods. Keep the same `document` on both objects. Omit `parent` on top-level definitions. Check ownership separately from dependencies. A receiver or type link alone does not express containment. Include every intended method in the visible set.

**Recheck removals when expanding the outline.** Page through `lotl_graph_context` with `kind: "relationships"` for the affected files. Match each old import, call or reference to the proposed design, including callers of moved definitions. A new object or link leaves the old connections intact. Preserve unaffected uses, even when grouped with a removed one.

For each obsolete use, anchor the exact relationship `target`. In `changes`, use `{"kind":"remove","target":{"anchor":"old-call"}}` or, for a one-to-one substitution, `{"kind":"replace","target":{"anchor":"old-call"},"replacement":{"component":"new-call"}}` where `new-call` names a proposed relationship. Include change IDs in `presentation.default_visible` and sort the entire list lexicographically without duplicates. Before submission, verify the outline’s removals are accounted for and report any missing anchors.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
