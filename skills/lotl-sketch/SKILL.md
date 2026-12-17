---
name: lotl-sketch
description: Publish a file-level overview of a plan in the open LOTL Desktop project.
---

# LOTL Sketch

Use the user's current plan or supplied topic. Anchor existing files by their exact document targets and add proposed paths under `documents`. Describe each affected file's responsibility and draw only dependencies that matter to the plan. Use `file_dependency` relationships between whole-file targets when graph context advertises that capability. Otherwise describe planned links in file notes. Keep `objects` and `walkthroughs` empty. Proposed files and links are design decisions, so explain any assumption that changes the plan.

Draw every `file_dependency` **provider → consumer**. If `main.py` imports `db.py`, use `{"kind":"file_dependency","source":{"component":"db"},"target":{"anchor":"main"}}` for a proposed `db.py` and an existing `main.py`. Either endpoint can be observed or proposed. Before submitting, read each link as “`target` depends on `source`” and check it against the plan.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

Keep `documents`, `relationships` and `changes` as maps keyed by local ID. A proposed file entry looks like `"orders":{"logical_path":"orders.py","language":"python"}`. Use notes for responsibilities.

**Check what goes away.** A sketch overlays the graph. Adding a path through a service leaves the old direct dependency in place. Page through `lotl_graph_context` with `kind: "relationships"` for affected files. For each existing use, decide whether it stays, disappears or moves. Check every import and call behind a grouped arrow. Keep uses the plan still needs.

Copy each superseded entry’s exact `target` into a relationship anchor. In `changes`, use `{"kind":"remove","target":{"anchor":"old-call"}}` for a dropped use or `{"kind":"replace","target":{"anchor":"old-call"},"replacement":{"component":"new-link"}}` for a one-to-one substitution. For a split, remove the old use and add the new links separately. Include change IDs in `presentation.default_visible` and sort the entire list lexicographically without duplicates. Before submission, verify every obsolete use is covered. Flag missing anchors instead of guessing or removing a whole file.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
