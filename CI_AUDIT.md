# CI audit — SystemPulse

Last detected failure: build

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (C#)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
# TODO: scrie aici comenzile reale de rulare pentru acest proiect
```
