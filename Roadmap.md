# Roadmap

360GS Studio is being developed in staged releases. The exact contents can move when testing exposes a more important reliability or usability problem.

## Development milestones

- **v0.1 — Foundation:** architecture contracts, migration, persistent jobs, the projection engine, CLI, licensing, CI and benchmark fixtures.
- **v0.2 — Workstation shell:** docked workspace, Midnight theme, language packs, project browser, job queue and diagnostics.
- **v0.3 — Unified projection:** cached previews, resource-aware batching, image/video exports, presets and COLMAP rigs.
- **v0.4 — Pipeline integration:** connect inherited frame review, masking, SfM, dataset, scaling, preview and trainer operations to versioned jobs and artifacts.
- **v0.5 — UI polish and usability:** improve visual hierarchy, spacing, icons, previews and interaction states; finish Persian/RTL presentation; validate high-DPI scaling, accessibility, keyboard operation and perceived responsiveness.
- **v0.9 — Public beta:** component management, updater and rollback, installer, sample projects, hardware reporting and recovery testing.
- **v1.0 — Stable:** complete acceptance testing, reproducible releases and proven non-destructive project migration.

## UI quality gate

The public beta should not be declared ready until:

- All workspaces share a consistent visual language and interaction model.
- English and Persian layouts contain no clipped, overlapping or unintentionally untranslated user-facing text.
- The UI works at common Windows scaling levels from 100% through 200%.
- Empty, loading, running, successful, failed and recovery states are easy to understand.
- Primary operations are keyboard accessible and have visible focus indicators.
- Cached preview interaction reaches the 150 ms p95 target on the reference system.
- Representative users have completed the main 360°-to-dataset workflow and their most important usability findings have been addressed.

Post-v1 candidates include audio passthrough, AV1 export, Linux support, plugin APIs, remote jobs and additional language packs. Embedded training remains out of scope unless separately approved.
