# Cursor — JK Lifestyle Digital Platform

Agent entry notes for this repository.

## Source of truth

| File | Purpose |
| ---- | ------- |
| [`docs/README.md`](docs/README.md) | Engineering documentation index (approve first) |
| [`PROJECT_GUIDELINES.md`](PROJECT_GUIDELINES.md) | Full AI engineering guidelines |
| [`.cursor/rules/`](.cursor/rules/) | Always-on Cursor rules (stack-specific) |

## Current phase

**Phase 0 — Project Foundation (documentation only)**

- No production application code until the `/docs` repository is fully approved
- Create docs one at a time, in numeric order (`00` → `19`), with approval at each step
- Follow the mandatory workflow and approval cycle in `PROJECT_GUIDELINES.md`

## Target layout (after docs approval)

```
website/     Next.js — corporate websites
erp/         Next.js — ERP / business modules
mobile/      Flutter
backend/     NestJS API
ai/          FastAPI
docker/      Compose & Dockerfiles
.github/     GitHub Actions
docs/        Engineering documentation
```

Do not scaffold these app folders until documentation and monorepo structure (`05_MONOREPO_STRUCTURE.md`) are approved.
