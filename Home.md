# nasa-service-api

Cosmic Arcana NASA service (NestJS): the window to the real sky. Fetches, normalizes and caches NASA data so readings can draw on real astronomy without pretending it's science. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  ai_service_api[ai-service-api]
  api_nasa_gov(api.nasa.gov):::external
  nasa_service_api[nasa-service-api]
  ai_service_api -->|TCP| nasa_service_api
  nasa_service_api -->|HTTP| api_nasa_gov
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Calls

- `api.nasa.gov` over HTTP

### Called by

- [ai-service-api](https://github.com/Cosmic-Arcana/ai-service-api/wiki) over TCP

## Security and dependencies

Open Dependabot alerts: 3 critical, 8 high, 8 medium, 1 low.
Packages in GitHub's dependency graph: 668.

- [Security policy](https://github.com/Cosmic-Arcana/nasa-service-api/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/nasa-service-api/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/nasa-service-api/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
