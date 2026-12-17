---
name: lotl-walkthrough
description: Publish an ordered walkthrough of an existing flow or named proposed design.
---

# LOTL Walkthrough

Trace the requested flow using source and exact graph anchors. Default to observed code. For a proposed-design walkthrough, identify the outline and label proposed behavior. Create an ordered sequence of steps with focused files or definitions, short notes, and selective highlights. Set each step's visibility explicitly. See [the example](references/walkthrough.json) for the document shape. Its project and targets are illustrative.

Order steps by the flow being explained. Dependency arrows always run **provider → consumer**, even when the walkthrough visits the caller first. If `main()` calls `load()`, any sketch relationship for that call has `source` = `load()` and `target` = `main()`. Verify each added link independently of step order.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

Keep `documents`, `relationships` and `changes` as maps keyed by local ID. A proposed file entry looks like `"orders":{"logical_path":"orders.py","language":"python"}`.

For proposed designs with `synthetic_containment` in graph context, preserve each nested object's `parent` ID. For example, a method of the proposed class keyed `manager` has `"parent":"manager"` and the same `document`. Showing the method reveals its enclosing class. List the other methods only in steps that need them.

For proposed designs only, check which existing connections disappear or move. Page through `lotl_graph_context` with `kind: "relationships"` and anchor each affected use by its exact `target`. Carry over the design’s `changes` using `remove` for obsolete links and `replace` for one-to-one substitutions. Include the change IDs in each step’s `visible` list while the change applies. Keep them out of steps showing the original design. Sort each visibility list lexicographically without duplicates. Adding a new link alone leaves the old one intact.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
