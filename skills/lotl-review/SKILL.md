---
name: lotl-review
description: Review how the open LOTL project is organized and publish anchored findings.
---

# LOTL Review

Start with the project's responsibilities and the effects of realistic changes. Use `lotl_graph_context` with `kind: overview` and an optional directory or file `logical_path` when the connector supports it. Inspect which exports callers use. The overview samples the evidence, so follow up with exact file queries and source as needed. Distinguish runtime calls, type dependencies, and test use where the evidence supports it.

Check source before judging whether a file owns unrelated responsibilities, should move, or should be split or merged. Check whether the source checkout matches the graph snapshot, and disclose material scope or coverage gaps. Treat graph density and file counts as prompts to investigate. Review the current architecture. Publish concise notes anchored to the evidence, and summarize strengths and specific improvements in chat. If there are no substantiated findings worth annotating, report the scope and result in chat.

Read dependency arrows as **provider → consumer**. If `main.py` imports `db.py`, `main.py` is the consumer. In sketch relationships `source` is the provider and `target` is the consumer. Check each finding against the actual import or use before publishing.

Use `lotl_graph_context` on the connected LOTL Desktop project for the current basis, a complete example, and exact graph targets. Preserve the graph digest when paging. Read the local checkout separately when source is needed. If access is unavailable, tell the user what to open or enable in LOTL Desktop.

The explicit command authorizes publishing to the connected project unless the user requests a draft. Start from the returned example and keep its basis. Use fresh sketch IDs and copy exact anchor targets. Call `lotl_submit_sketch` once per document. If the connection closes during submission, check whether it appeared before creating a new ID. Report successful receipts and where to find the result in Sketches.
