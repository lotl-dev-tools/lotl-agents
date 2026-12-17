---
name: lotl-proposal
description: Publish competing file-level sketches for one feature in LOTL Desktop.
---

# LOTL Proposal

Publish two or three distinct approaches to the same goal and constraints as separate named sketches on one graph basis. Explain the main trade-off for each and return their names and IDs together. Keep each plan at file level, with exact document anchors, proposed file paths, responsibility notes, and key file dependencies. Use `file_dependency` when graph context advertises it, and file notes otherwise. Keep `objects` and `walkthroughs` empty. If the graph changes while publishing the set, report any drafts already published and resolve the new basis before preparing any replacements.

In every alternative, draw `file_dependency` **provider → consumer**. If `main.py` imports `db.py`, `source` is `db.py` and `target` is `main.py`. Before submitting each sketch, verify that “`target` depends on `source`” matches that alternative, regardless of which files are proposed.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

Keep `documents`, `relationships` and `changes` as maps keyed by local ID. A proposed file entry looks like `"orders":{"logical_path":"orders.py","language":"python"}`. Use notes for responsibilities.

**Check removals separately for each alternative.** Page through `lotl_graph_context` with `kind: "relationships"` for affected files. Compare each existing import and call with each plan. Adding an intermediary leaves the original direct link in place unless you explicitly mark it removed. Preserve any uses that still apply, even within the same grouped arrow.

Anchor each superseded relationship by its exact `target`. In `changes`, use `{"kind":"remove","target":{"anchor":"old-call"}}` or, for a one-to-one substitution, `{"kind":"replace","target":{"anchor":"old-call"},"replacement":{"component":"new-link"}}`. Include change IDs in that alternative’s `presentation.default_visible` and sort the entire list lexicographically without duplicates. Before submission, check for obsolete links and report any missing anchors.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
