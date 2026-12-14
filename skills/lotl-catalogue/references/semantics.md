# Semantic catalogue decisions

A semantic catalogue maps exact external symbol identities to decisions used by LOTL's analysis. The project overrides the user-wide catalogue for the same identity, and user-wide rules override built-ins. Agents write project rules. Preserve higher-scope decisions unless the project can justify overriding that exact symbol.

- **Boundary** means interaction with an external system, such as a file, network service, device, environment or subprocess. A **source** brings data into the program (a filesystem read). A **sink** sends data or effects out (a filesystem write). Use **source and sink** when the operation actually does both (a request that sends data and reads a response).
- **Support** means an incidental operation, such as diagnostic instrumentation under the project's policy. An external dependency can perform ordinary computation without providing a boundary.
- **Exclude** is a deliberate decision to omit the symbol from semantic classification. When evidence is missing, leave it unclassified. An unresolved call is never an exact symbol to classify.

Read actual call sites and the dependency's behavior. Use the exact `symbol` from context and a unique `rule_id`. Decisions are `{"kind":"boundary","role":"source"}` (also `sink` or `source_and_sink`), `{"kind":"support"}`, or `{"kind":"exclude"}`. An exact boundary match makes the directly calling transformation red. The rule describes that external operation and does not classify callers transitively.
