# Architecture Notes

This document complements README.md with system decomposition and ownership boundaries.

- `apps/web`: UX, realtime UI, PWA shell.
- `apps/api`: REST/WebSocket APIs, orchestration, policy guard.
- `packages/ui`: thematic components and motion primitives.
- `packages/types`: shared contracts.
- `packages/sdk`: typed clients.
- `infra/*`: deployment primitives.

Core principle: keep integration adapters isolated from core domain services to avoid vendor lock-in.
