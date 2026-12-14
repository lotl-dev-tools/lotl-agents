---
name: lotl-catalogue
description: Set up and verify the open LOTL project's semantic catalogue.
---

# LOTL Catalogue

Read [semantic catalogue decisions](references/semantics.md) before classifying. Call `lotl_catalogue_context` for graph digest, expected revision, effective rules, and exact unclassified external symbols. Follow `next_offset` and keep all evidence on the same graph and revision. If user-wide rules are pending, the owner applies them in Settings → Catalogues.

Use the checkout and dependency behavior to justify decisions. Review the existing project catalogue and preserve rules outside the requested scope. Submit the complete project catalogue with `lotl_submit_catalogue` using the graph digest and expected revision. A first-time catalogue may be empty when review finds no custom rules. If submitting fails or times out, re-read before retrying. If the project, graph, or rules changed, reassess the proposed rules against the current context. A request limited to review ends after reporting findings.

Verify the saved rules and revision by reading context again. Report enabled status and significant classification changes or undecided symbols. An existing disabled catalogue stays disabled. Point the user to System → Catalogue setup → Check setup.

Use the connected LOTL Desktop project. If access is unavailable, tell the user what to open or enable in Desktop.
