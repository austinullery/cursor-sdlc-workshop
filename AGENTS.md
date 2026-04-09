# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Cursor SDLC Workshop** repository — a training tool for Cursor's GTM team. It contains multiple independent React+Vite frontend apps with **no backend, no database, no Docker, and no external service dependencies**.

### Key apps and ports

| App | Path | Port | Package Manager |
|---|---|---|---|
| LinkedOut Team 1 | `linkedout/team_1/` | 3001 | npm (`package-lock.json`) |
| LinkedOut Team 2 | `linkedout/team_2/` | 3002 | npm |
| LinkedOut Team 3 | `linkedout/team_3/` | 3003 | npm |
| LinkedOut Team 4 | `linkedout/team_4/` | 3004 | npm |
| LinkedOut Team 5 | `linkedout/team_5/` | 3005 | npm |
| Workshop Slides | `workshop-slides/` | 5175 | npm (`package-lock.json`) |

### Running apps

Each app is independent. To run any app: `cd <app-path> && npm run dev`.

### Lint / Build

- **Lint**: Only `workshop-slides` has ESLint configured — run `npm run lint` from that directory.
- **Build**: All apps support `npm run build` (Vite production build).
- The LinkedOut team apps use Vite 5 (CJS API deprecation warning is expected and harmless).
- The `workshop-slides` app uses Vite 7.

### Archive and template directories

The `archive/` directory contains past participant projects and is kept for reference only — no need to install or run these. The `projects/project_template/` is a starter template with no runtime.
