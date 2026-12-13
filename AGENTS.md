# Instructions for Codex
- Treat SPECIFICATION.md as the approved scope and ACCEPTANCE_CRITERIA.md as the release gate. Read all module documents before implementation.
- Implement modularly and test internally; no intermediate public releases. Do not silently remove features or substitute placeholders for working functionality.
- Never modify game archives, maps, client files or server databases. Server imports are offline and optional. No telemetry, external classification service or mandatory network access.
- Keep each client catalog isolated. Preserve user edits across scans and schema migrations. Never claim a model is verified without manual confirmation.
- Use actual format fixtures and real client tests; do not invent asset paths, DBC fields, coordinate transforms or Noggit interfaces. Document unsupported variants and unresolved issues.
- Use safe bounded binary parsing, parameterized SQL, cancellation, atomic writes and safe extraction. Do not execute imported SQL as arbitrary code.
- Maintain tests, CHANGELOG and documented build steps. Record architectural decisions and ask the owner before changing approved scope. No publishing or tagging v1.0.0 until acceptance checks pass and owner approves release.
- Proposed implementation details in these documents are defaults, not independently approved requirements. Validate them before committing to dependencies or schemas.
