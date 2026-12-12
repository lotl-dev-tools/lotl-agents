---
name: lotl-sketch
description: Publish a sketch or walkthrough in the open LOTL Desktop project, or review and set up that project's semantic catalogue. Not for ordinary code explanations.
---

# LOTL Sketch

Use the `lotl` MCP server bundled with LOTL Desktop. If it can’t connect or
access is off, tell the user what to open or enable. Do not ask for their
sign-in credentials, mint a hosted token, switch projects, or look for a
different endpoint to work around a refusal.

## Project catalogue setup

When asked to set up or revise the open project's catalogue, call
`lotl_catalogue_context`. It gives the current `graph_digest`,
`expected_revision`, built-in, user-wide, and project rules, and pages of exact external
symbols not yet classified. Pass `offset: next_offset` for more; if the digest
or revision changes mid-review, read the current context again.
If the tool reports pending user-wide rules, ask the owner to apply them in
Settings → Catalogues before retrying. Only the owner can edit user-wide rules.

Use the checkout and the dependency's documented behavior to choose rules
for observed symbols. Copy the full `symbol` identity verbatim into each rule.
Each rule has a unique `rule_id`, a `symbol`, and a `decision`: use
`{"kind":"boundary","role":"source"}` (or `sink` or `source_and_sink`) for I/O,
`{"kind":"support"}` for incidental helpers, or `{"kind":"exclude"}` only when
the symbol should be omitted from semantic classification. Unknown or unresolved
calls do not warrant guessed rules. Leave built-in and user-wide decisions alone unless the project
has a concrete reason to override that exact symbol.

When asked to apply setup, call `lotl_submit_catalogue` with the tool's graph
digest and expected revision and the complete `catalogue`. Start from `example`
or preserve existing project rules that you are not revising. First-time setup
may submit an empty catalogue if review found no warranted rules; do not use an
empty submission to wipe another catalogue. Don't submit if asked only for a
review. If the call fails or times out, read the current context before retrying.
Report what changed and point the user to **System → Catalogue setup → Check
setup**. An existing disabled catalogue remains disabled after a submission.

## Sketches

1. Call `lotl_graph_context` to confirm the open project and get the current
   `basis` and a complete example. Browse by `kind` and `logical_path` to find
   the relevant files, definitions, or relationships. Use the returned
   `next_offset` to page and pass `basis.graph_manifest_digest` with subsequent
   calls so the evidence all refers to the same graph. The graph is structural
   evidence, not source text. If needed, read the relevant checkout files
   available to you and distinguish what the graph shows from what you infer.
2. Build one complete sketch from the returned example. Keep its schema and
   basis unchanged, choose a fresh `sketch_id`, and copy tool-returned targets
   exactly into `anchors`. Write a few concrete notes explaining the order,
   data, or boundary that matters. Use a walkthrough only when stepping
   through the graph helps; see [the example](references/walkthrough.json)
   for the shape of notes, highlights, and steps. Its project and targets are
   illustrative, not values to submit.
3. When the user asked to create the sketch, call `lotl_submit_sketch` once with
   the whole document. Do not publish when they ask only for a draft. On a
   stale basis, fetch the graph again and rebuild the affected anchors. An
   unchanged retry is safe, but if the connection closes during submission,
   check whether the sketch appeared before choosing a new ID.

Report the returned sketch ID and tell the user to open it in the desktop
Sketches panel (use **Refresh** if needed). Do not claim it was published
unless the tool returned a receipt.
