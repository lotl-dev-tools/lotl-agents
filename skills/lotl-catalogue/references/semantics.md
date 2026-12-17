# Semantic catalogue decisions

Resolution identifies the operation at a particular call site. Classification describes that operation. LOTL infers colours from the resulting behaviour. Never assign a role to a directory, file, definition or spelling.

## Reusable API returns

Check the effective `returns` in each catalogue. A return describes a reliable API contract and has no colour. Add it to the project catalogue only if missing or deliberately overriding another layer. For example, this built-in relationship lets LOTL follow a connection to its methods.

```json
{"symbol":{"language":"python","namespace":"package:sqlite3","module":["sqlite3"],"path":["connect"]},"result":{"language":"python","namespace":"package:sqlite3","module":["sqlite3"],"path":["Connection"]}}
```

Check the actual receiver and the API contract. A conditional return or one observed instance does not prove a general rule. Prefer a reusable return even if there is only one current caller. Preview it and check inferred methods before adding fallback evidence. Inspect `inferred_symbol` alongside the scanner claim. Keep all unrelated rules and returns when saving.

## Resolution evidence

Use the exact site token, language and operation name returned by the calls page. Line and UTF-8 byte column are one-based. `scanner` is the original claim. Check the effective decision in `matched_rule` and inspect each site’s `evidence` when present. For a scanner candidate, the proposed module and member path must match an observed candidate. An identified package must also match. A matching call name is necessary but insufficient.

Trace the binding from its source through all relevant paths. For example, follow a connection factory through a context manager to the receiver of an SQL call. For browser globals, check the runtime and rule out local bindings. For assertions, inspect the actual base class and overrides. Check dependency behaviour against its installed source or authoritative documentation. Keep uncertain, ambiguous and unsupported sites visible in the report. Never submit an ineligible site, a guessed package, a wildcard or an internal graph edge.

Only submit source-free metadata. State the binding evidence briefly without code excerpts, credentials, argument values or sensitive literals. Use an existing exact symbol from the catalogue whenever possible. Otherwise use the scanner's symbol language, a package namespace, the canonical module and the full exported member path. JavaScript and TypeScript use `ecmascript`. For web platform operations follow the built-in `package:web` identities. A verified external identity can remain semantically unclassified.

## Decisions

Project rules override user-wide rules, which override built-ins for the same symbol. Agents write only project rules. Keep exact symbol identities and unique rule IDs.

- **Boundary** is interaction with an external system. A source brings data in, a sink sends effects out, and an operation doing both is a source and sink. Check storage, files, processes, network, environment, devices and user interaction.
- **Support** is incidental work such as assertions or diagnostics under project policy. Inspect tests for real I/O as well.
- **Exclude** intentionally omits an operation from semantic classification. Use it for established non-semantic operations when justified. Missing evidence stays open.

Use `{"kind":"boundary","role":"source"}` (or `sink` or `source_and_sink`), `{"kind":"support"}` or `{"kind":"exclude"}`. Direct boundary calls make the enclosing transformation red. A value-returning transformation otherwise stays blue. Orange requires a non-value-returning transformation with at least one support outcome and no disqualifying outcomes. A top-level call can match without recolouring a function. Mixed file colours may aggregate to blue.

## Submission and preview

Start with the summary's `project.catalogue` or `example`. Supply the current graph digest, expected revision, complete catalogue and optional resolution groups. Example shape with an existing built-in classification (replace placeholders and preserve unrelated entries) —

```json
{
  "graph_digest": "<current graph digest>",
  "expected_revision": 0,
  "catalogue": {
    "schema": "lotl.semantic-catalogue/v0.1",
    "catalogue_id": "project-semantics",
    "version": "1",
    "rules": []
  },
  "extend_resolutions": true,
  "resolutions": [{
    "sites": ["<site token>"],
    "symbol": {"language":"python","namespace":"package:sqlite3","module":["sqlite3"],"path":["Connection","execute"]},
    "basis": "The receiver comes from the SQLite connection yielded by the imported connection factory."
  }]
}
```

For a new decision add `{"rule_id":"unique.id","symbol":{...},"decision":{...}}` to the catalogue rules. Send the entire submission as the value of `preview` to the context tool before saving. Omit `resolutions` to keep saved evidence. For additions, set top-level `extend_resolutions` to true and supply only new sites. Each site may occur once. For corrections or removals, page all calls, reconstruct all groups from `evidence`, check against `project.resolution_summary.sites` and send the complete corrected list without the extend flag. An empty replacement clears evidence.

The graph and revision protect the review and submission. After a rescan, LOTL retains matching evidence and drops removed or rebound sites. Where flow information is unavailable a file edit may expire evidence. Reinvestigate pending calls and report expired sites. No catalogue rewrite is needed solely because the graph changed.

A catalogue is limited to 128 rules and returns combined and 24 KiB. Evidence is limited to 96 KiB, with one line of up to 512 bytes per basis. Group verified sites by identical identity and rationale. If limits prevent a complete submission, report the limit and outstanding work. Never truncate an existing catalogue or claim success after a partial review.
