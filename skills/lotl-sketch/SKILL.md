---
name: lotl-sketch
description: Publish a file-level overview of a plan in the open LOTL Desktop project.
---

# LOTL Sketch

Use the user's current plan or supplied topic. Anchor existing files by their exact document targets and add proposed paths under `documents`. Describe each affected file's responsibility and draw only dependencies that matter to the plan. Use `file_dependency` relationships between whole-file targets when graph context advertises that capability. Otherwise describe planned links in file notes. Keep `objects` and `walkthroughs` empty. Proposed files and links are design decisions, so explain any assumption that changes the plan.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
