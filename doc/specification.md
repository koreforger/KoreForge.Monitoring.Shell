# KoreForge.Monitoring.Shell — Specification

**Status**: Draft v0.1 — design only, implementation not started.

This document is the per-repo specification for the shell application. The cross-cutting design (manifest contract, capability registry, build sequence) lives in [docs/ecosystem/monitoring-shell-spec.md](../../../docs/ecosystem/monitoring-shell-spec.md). This file focuses on what *this repository* contains and how it is built, deployed, and developed.

## 1. Overview

`KoreForge.Monitoring.Shell` is the Vue 3 single-page application that hosts the KoreForge monitoring experience. It does not contain application-specific UI; instead, it loads a manifest from a target KoreForge application, resolves each declared capability to a registered Vue component, and renders the result.

It is the only deployable front-end product in the ecosystem. Every other `eco-web/*` repo is an npm component library consumed by this shell.

### Repository Identity

| Field | Value |
|-------|-------|
| NPM Name | `@koreforge/monitoring-shell` (private; not published) |
| Repository | `eco-web/KoreForge.Monitoring.Shell` |
| License | MIT |
| Vue Version | `^3.5.0` |
| Build Tool | Vite (application mode) |
| Bundled component packages | `@koreforge/vue-scripts`, `@koreforge/jex-vue`, `@koreforge/kafka-vue` |
| Backend contract | `KoreForge.Monitoring.Contracts` (NuGet) |

## 2. Responsibilities

### In scope

- Connecting to one or more KoreForge applications by URL.
- Fetching the monitoring manifest, pipeline definition, and metric snapshot.
- Maintaining a live SignalR connection per active application for metric deltas and health changes.
- Rendering the pipeline diagram with live throughput, backlog, and status overlays.
- Resolving capability keys to registered Vue components (`@koreforge/jex-vue`, `@koreforge/kafka-vue`, `@koreforge/vue-scripts`, EventReader-specific components, generic fallback).
- Multi-app navigation (pick an app, persist the selection, switch between apps).
- Connection-state surface (banner, retry, reconnect on drop).
- Theming (light/dark, optional `prefers-color-scheme` follow).

### Out of scope

- Authentication / authorisation logic (the host application provides cookies or bearer tokens; the shell forwards them).
- Cluster-wide rollups across multiple apps. Each app is rendered in isolation in v1.
- Long-term metric storage or trend charts beyond what a single SignalR session provides. Historical analysis belongs in Grafana/Prometheus, not the shell.
- Mutation of application configuration (other than what individual capability panels expose, e.g. `JexScriptPanel` saving a script).

## 3. Repository Layout

```
KoreForge.Monitoring.Shell/
├── src/
│   ├── App.vue
│   ├── main.ts
│   ├── router/
│   │   └── index.ts                      # /, /app/:appId, /app/:appId/:capabilityKey
│   ├── stores/                           # Pinia
│   │   ├── appStore.ts                   # Active app, list of registered apps
│   │   ├── manifestStore.ts              # Per-app manifest + capabilities
│   │   ├── pipelineStore.ts              # Pipeline graph (nodes + edges)
│   │   ├── metricStore.ts                # Live metric values
│   │   └── healthStore.ts                # Health snapshot + history of changes
│   ├── services/
│   │   ├── MonitoringApiService.ts       # HTTP client (manifest, pipeline, snapshot, health)
│   │   ├── SignalRMetricStream.ts        # Hub connection, delta application, reconnection
│   │   └── CapabilityLoader.ts           # Capability key → Vue component
│   ├── components/
│   │   ├── shell/
│   │   │   ├── AppSelector.vue
│   │   │   ├── ConnectionBanner.vue
│   │   │   └── CapabilityNav.vue
│   │   ├── pipeline/
│   │   │   ├── PipelineDiagram.vue       # Vue Flow renderer
│   │   │   ├── PipelineNode.vue
│   │   │   ├── PipelineEdge.vue
│   │   │   └── NodeMetricOverlay.vue
│   │   └── panels/
│   │       ├── CapabilityPanelHost.vue   # Resolves and renders for one capability
│   │       ├── GenericMetricPanel.vue    # Fallback for unknown keys
│   │       └── HealthPanel.vue
│   ├── registry/
│   │   ├── componentRegistry.ts          # key → Component map
│   │   └── index.ts                      # Registers built-ins + imported packages
│   └── contracts/
│       └── monitoring.ts                 # TS mirrors of KoreForge.Monitoring.Contracts
├── public/
│   └── apps.json                         # Default registered apps (overridable at runtime)
├── doc/
│   └── specification.md
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## 4. Application Bootstrap

```typescript
// main.ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import { createRouter, createWebHistory } from 'vue-router'
import App from './App.vue'
import { registerAllComponents } from './registry'

registerAllComponents()

createApp(App)
  .use(createPinia())
  .use(createRouter({ history: createWebHistory(), routes: [...] }))
  .mount('#app')
```

The shell ships with all reusable component packages **statically imported and registered**. There is no runtime plugin loading — unknown capability keys resolve to `GenericMetricPanel` rather than triggering a dynamic import.

## 5. Application Discovery

The shell loads a list of registered applications at startup from `/apps.json` (served alongside the bundle). Each entry:

```json
{
  "apps": [
    {
      "id": "eventreader-prod-01",
      "displayName": "EventReader (PROD)",
      "baseUrl": "https://eventreader.prod.internal"
    },
    {
      "id": "eventreader-staging",
      "displayName": "EventReader (STAGING)",
      "baseUrl": "https://eventreader.staging.internal"
    }
  ]
}
```

Users can also add ad-hoc apps via `AppSelector` (persisted to `localStorage`).

## 6. Connection Lifecycle

For each active app:

1. `GET {baseUrl}/monitoring/manifest` → populates `manifestStore`.
2. `GET {baseUrl}/monitoring/pipeline` → populates `pipelineStore`.
3. `GET {baseUrl}/monitoring/metrics/snapshot` → seeds `metricStore`.
4. Open SignalR connection to `{baseUrl}{manifest.stream}`.
5. Apply `MetricDelta` and `HealthChanged` messages as they arrive.
6. Every 60s, re-fetch the metric snapshot to correct any drift.

Connection state is exposed by `appStore.connectionState` for `ConnectionBanner` to render.

## 7. Routing

| Route | Component | Purpose |
|---|---|---|
| `/` | `Home.vue` | App picker / overview |
| `/app/:appId` | `AppOverview.vue` | Pipeline diagram + health summary (default landing) |
| `/app/:appId/pipeline` | `PipelineDiagram.vue` | Pipeline alone, full-bleed |
| `/app/:appId/c/:capabilityKey` | `CapabilityPanelHost.vue` | Single capability panel, full-bleed |

The sidebar nav (`CapabilityNav`) is built dynamically from `manifestStore.capabilities`.

## 8. Component Packages Consumed

| Package | What the shell uses |
|---|---|
| `@koreforge/vue-scripts` | Composables only (`useScriptApi`, `useScriptEditor`) — used by other panels indirectly through `@koreforge/jex-vue`. |
| `@koreforge/jex-vue` | `JexScriptPanel`, `JexEditorPanel`, `JexTestPanel`, `JexRuntimeModelPanel`. Registered against capability keys `jexScripts`, `jexEditor`, `jexTest`, `runtimeModel`. |
| `@koreforge/kafka-vue` | `KafkaConsumerPanel`, `KafkaLagPanel`, `KafkaTopicPanel`. Registered against `kafkaConsumer`, `kafkaLag`, `kafkaTopic`. |

EventReader-specific components (`DurableBacklogPanel`, `ShardWorkerPanel`) live in this repo under `src/components/eventreader/` until they justify extraction into their own npm package.

## 9. Backend Contracts Consumed

All endpoints are application-relative (`{baseUrl}/monitoring/*`):

| Endpoint | Purpose |
|---|---|
| `GET /monitoring/manifest` | Application identity + declared capabilities |
| `GET /monitoring/pipeline` | Pipeline graph (nodes + edges) |
| `GET /monitoring/metrics/snapshot` | Full current metric set |
| `GET /monitoring/health` | Health snapshot |
| Capability `endpoint` (varies) | Each capability declares its own endpoint(s) |
| SignalR `/monitoring/hub` | `MetricDelta`, `HealthChanged`, capability-specific events |

Wire formats are defined in [docs/ecosystem/monitoring-shell-spec.md §4–5](../../../docs/ecosystem/monitoring-shell-spec.md). DTO mirrors live in `src/contracts/monitoring.ts`.

## 10. Capability Registry

```typescript
// registry/index.ts
import { registerComponent } from './componentRegistry'

import GenericMetricPanel    from '@/components/panels/GenericMetricPanel.vue'
import PipelineDiagram       from '@/components/pipeline/PipelineDiagram.vue'
import HealthPanel           from '@/components/panels/HealthPanel.vue'

import { JexScriptPanel, JexEditorPanel, JexRuntimeModelPanel } from '@koreforge/jex-vue'
import { KafkaConsumerPanel, KafkaLagPanel, KafkaTopicPanel }   from '@koreforge/kafka-vue'

import DurableBacklogPanel from '@/components/eventreader/DurableBacklogPanel.vue'
import ShardWorkerPanel    from '@/components/eventreader/ShardWorkerPanel.vue'

export function registerAllComponents(): void {
  registerComponent('__generic',       GenericMetricPanel)
  registerComponent('pipeline',        PipelineDiagram)
  registerComponent('health',          HealthPanel)
  registerComponent('jexScripts',      JexScriptPanel)
  registerComponent('jexEditor',       JexEditorPanel)
  registerComponent('runtimeModel',    JexRuntimeModelPanel)
  registerComponent('kafkaConsumer',   KafkaConsumerPanel)
  registerComponent('kafkaLag',        KafkaLagPanel)
  registerComponent('kafkaTopic',      KafkaTopicPanel)
  registerComponent('durableBacklog',  DurableBacklogPanel)
  registerComponent('shardWorkers',    ShardWorkerPanel)
}
```

Resolution (in `componentRegistry.ts`):

1. Exact match on the manifest's `component` string.
2. Prefix match (`jexScripts.ingest` → `jexScripts`).
3. Fallback to `GenericMetricPanel` driven by `metricsPrefix`.

## 11. Theming

The shell uses Vuetify 3 for layout primitives (app bar, navigation drawer, cards) plus the `--kf-*` CSS custom properties from `@koreforge/vue-scripts` for embedded panels.

Themes:

| Theme | Source |
|---|---|
| `light` (default) | `vuetify` light + `@koreforge/vue-scripts/theme/default.css` |
| `dark` | `vuetify` dark + `@koreforge/vue-scripts/theme/dark.css` |

Theme follows `prefers-color-scheme` unless overridden by the user (persisted to `localStorage`).

## 12. Build & Deployment

- `npm run dev` — Vite dev server with `apps.json` mocked to point at a local test app.
- `npm run build` — Production bundle into `dist/`.
- `npm run preview` — Serve the production build locally.

Deployment artefact is the `dist/` folder served by any static host. The shell makes only same-origin or CORS-enabled requests to the configured app `baseUrl`s.

CI (`.github/workflows/ci.yml`) runs:

1. `npm ci`
2. `npm run typecheck`
3. `npm run lint`
4. `npm run test`
5. `npm run build`

This repository is not published to npm. Releases produce a tagged container image (planned `koreforger/monitoring-shell:vX.Y.Z`) and a versioned static-bundle archive.

## 13. Non-Goals (v1)

- Authentication UI (login forms, OAuth flows).
- Multi-tenant administration (user/role management).
- Editing pipeline topology in the browser.
- Cross-application correlated views.
- Mobile-optimised responsive layout — tablet+ desktop only.
- Internationalisation — English only.
- Storybook — deferred to v2.
