---
name: lotl-catalogue
description: Exhaustively review the open LOTL project's calls, resolve evidenced external operations, and preview, save and verify its semantic catalogue.
---

# LOTL Catalogue

Review the entire project on the first run or when a full audit is requested. On later runs, review every pending call and check for newly missing operations throughout the checkout. Read [semantic catalogue decisions](references/semantics.md) first. A narrower user request limits the review. Review-only requests end before submission.

## Establish the scope

1. Read `lotl_catalogue_context({})` and `lotl_graph_context({"kind":"overview"})`. Confirm the open project, graph and matching checkout. Pin all catalogue pages to the returned `graph_digest` and `expected_revision`, and graph pages to `graph_manifest_digest`. Restart the review if the basis changes. Apply pending user-wide changes in Settings → Catalogues through the owner.
2. Inventory all files and definitions using the graph pages and checkout. Account separately for unscanned files, missing facts and unavailable source. Inspect imports, dependency manifests, entry points, adapters, tests and helpers throughout the checkout. Seek operations independently of LOTL's classifications. Directory names help guide inspection and never establish a classification.
3. Follow every summary `next_offset` to collect exact unclassified symbols and all built-in rules and return identities. Check `standard_rule_count` and `standard_return_count`. User and project catalogues repeat in full. Independently page the context tool from offset 0 to the end with `kind: "calls"` for a first or full audit, or `kind: "pending"` for subsequent reviews. Pending includes previously investigated calls that still lack a matching rule. Use all calls if the project catalogue is absent, evidence is stale, the service lacks pending pages, or troubleshooting a conflict. Check distinct sites against `total`. Keep a ledger by file and pattern. If call pages are unavailable, report incomplete coverage.

## Resolve and classify

4. Account for every returned call, including candidates, dynamic calls and unsupported operations. Include already matched calls in full audits. Inspect actual call sites. Trace imports, aliases, receiver construction, parameters, implementations and possible shadowing. Group sites only when the same evidence holds for each. For internal targets missed by LOTL, report the locations and likely targets for scanner review. Never encode them as external packages.
5. Prefer reusable exact API return identities when the API contract proves a result type. Check existing returns and `inferred_symbol` first. Use site evidence only for remaining eligible calls whose exact external identity is established. Separately determine its semantics. Reuse effective built-ins and user rules wherever justified. Preserve unrelated project rules and valid evidence. Recheck stale evidence against the new source. Leave ambiguous calls open and explain why. Account for likely missing operations even when the scanner emitted no site.
6. Prepare the complete submission described in the reference. Preview it with `lotl_catalogue_context({"preview": ...})`, paging through the changes with the same preview and the returned offset. Check actual rule hits, affected definitions and colour changes. Investigate zero-hit rules, unchanged colours and surprising changes using the source and the classification policy. Correct mistakes and repeat the preview. Never fabricate evidence to reach a target count.

## Verify

7. Unless review-only, submit the verified arguments to `lotl_submit_catalogue` if the catalogue or evidence changed, or to record a first review. Keep disabled catalogues disabled. If the result is uncertain, re-read before retrying. Read context again and compare revision, enablement, rules, returns, evidence and coverage against the preview. Recheck changed call sites.
8. State whether the review was full or incremental. Report files and sites reviewed versus their respective totals, matched calls, changed definitions and files, unresolved and unclassified counts, ineffective rules, actionable gaps and examples. Distinguish prevented or incomplete review from unresolved cases investigated in full. An empty unclassified list alone never establishes completion. Give the user the Settings → Catalogues location.
