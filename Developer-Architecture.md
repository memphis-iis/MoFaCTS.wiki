# Developer Architecture

**Last Updated:** 2026-02-15 | **For:** Contributors

## Start Here

1. Run a local instance: [Local Install](Local-Install)
2. Understand system boundaries: [System Topology](#system-topology)

This document is the public architecture overview for MoFaCTS. It summarizes runtime boundaries, major subsystems, and key execution flows.

## System Topology

```text
Browser (Blaze + Svelte UI)
  -> Meteor DDP/WebSocket + HTTP
Meteor App Server (Node.js, methods/publications)
  -> MongoDB (collections in common/Collections.js)
  -> File storage (dynamic assets via ostrio:files)
```

## Application Layers

```text
svelte-app/
  mofacts/
    client/   (UI, routing, reactive state, experiment runtime)
    server/   (Meteor methods, publications, auth/security, migrations)
    common/   (shared constants/helpers + collection definitions)
    packages/ (custom Meteor packages for Microsoft auth)
```

## Key Runtime Patterns

- Meteor methods provide RPC-style write/business operations.
- Publications/subscriptions provide reactive read access.
- Shared collections are defined once in `mofacts/common/Collections.js`.
- Legacy Blaze remains heavily used while Svelte components are introduced in experiment flows.

## Primary Execution Flows

### 1) Client Action -> Method -> Database

1. UI event in `mofacts/client/views/...` triggers `Meteor.call` or `Meteor.callAsync`.
2. Server handler in `mofacts/server/methods.js` validates auth/input and performs DB updates.
3. Reactive publications push updates back to subscribed clients.

### 2) Subscription -> Reactive UI Update

1. Client subscribes to a publication.
2. Server publication in `mofacts/server/publications.js` returns cursor(s).
3. Meteor reactivity updates client-side query results and rerenders templates/components.

## Important Subsystems

- Adaptive learning engine: `mofacts/client/views/experiment/unitEngine.js`
- Trial/session orchestration: `mofacts/client/views/experiment/card.js`
- Core method surface: `mofacts/server/methods.js`
- Data publication layer: `mofacts/server/publications.js`
- Collection model: `mofacts/common/Collections.js`

## Operational Architecture Notes

- Primary deployment model is Docker Compose (`mofacts/.deploy/docker-compose.yml`).
- MongoDB runs as a separate container with authentication enabled.
- Build path uses a multistage Dockerfile (`Dockerfile`) to compile Meteor bundle and produce a runtime image.

## Current Structural Risks

- `methods.js` and `card.js` are monolithic and high-risk change points.
- Mixed Blaze/Svelte UI increases contributor onboarding complexity.
- API contracts for many methods are implicit and not yet fully documented.
- Method contract format is defined in [Developer API Method Contracts](Developer-API-Method-Contracts); catalog expansion remains ongoing.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Developer Data Model](Developer-Data-Model)
- [Local Install](Local-Install)
- [Settings.json Reference](Settings-json-Reference)
- [Developer API Method Contracts](Developer-API-Method-Contracts)
- [Troubleshooting](Troubleshooting)
- [Developer Documentation Map](Developer-Documentation-Map)
