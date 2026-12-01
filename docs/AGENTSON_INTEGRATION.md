# AgentSON Core integration

**Status:** Integration contract proposal  
**Date:** 2026-12-01

Agent Session Insights remains an independent offline analysis product. It can consume AgentSON files as one evidence source, but it must not require AgentSON Platform, a hosted account or network access to produce a local report.

## Dependency policy

- Prefer the documented AgentSON file/schema contract over imports from Core's internal Python modules.
- Do not depend on `agentson_platform` internals; that package is not the stable interchange API.
- Do not add a mandatory AgentSON Platform SDK, hosted API, authentication flow or upload step.
- Keep existing native Copilot, Claude, Codex, DeepSeek Harness, Cursor and Replit workflows working independently.
- If a Core Python package integration is later useful, make it an optional extra and pin a tested compatibility range.

## Evidence mapping

An imported AgentSON source should preserve:

- original session and source identifiers;
- producer/runtime identity and declared schema version;
- event identity and source ordering;
- recorded timestamps only (unknown remains unknown);
- observed usage only (unknown is not zero);
- provenance and transformation metadata;
- unsupported or omitted event coverage as explicit diagnostics.

Agent Session Insights may normalize events for report generation, but must not silently promote inferred values to observed facts. Any lossy mapping must be surfaced in coverage/warnings and traceable to the source.

## Integration stages

1. **File-level contract:** add an explicit AgentSON file/manifest source type and fixture-based tests.
2. **Compatibility matrix:** test representative schema versions and malformed/unsupported inputs.
3. **Optional package adapter:** only if it materially reduces maintenance; keep base installation offline and dependency-light.
4. **Cross-project release:** publish tested AgentSON schema support in the Agent Session Insights changelog.

## Acceptance criteria

- A local report can be generated from a selected AgentSON file with no network access.
- Source hashes and provenance survive collection.
- Missing timestamps, usage and unsupported event kinds remain unknown/visible.
- Native-source adapters continue to pass their existing tests.
- No raw source is uploaded or shared automatically.
