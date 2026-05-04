# KoreForge.Monitoring.Shell

The deployable Vue 3 SPA that hosts the KoreForge monitoring experience. Loads a manifest from any KoreForge application, resolves declared capabilities to registered Vue components, and renders the result.

**Status:** Design only — implementation not started.

## Documentation

- [doc/specification.md](doc/specification.md) — Repo layout, bootstrap, routing, capability registry, deployment.
- Cross-cutting design: [../../docs/ecosystem/monitoring-shell-spec.md](../../docs/ecosystem/monitoring-shell-spec.md)
- Workspace context: [../../docs/ecosystem/frontend-spec.md](../../docs/ecosystem/frontend-spec.md)

## Package

- npm: `@koreforge/monitoring-shell` (private; not published)
- Bundles: `@koreforge/vue-scripts`, `@koreforge/jex-vue`, `@koreforge/kafka-vue`

