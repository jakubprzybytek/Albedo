# Albedo

Astronomy calculations for an observer on Earth: React Router site, REST API on Lambda, calculation library with bundled JPL data (SST v4, pnpm). What it is and the layout: [README.md](README.md); how it fits together: [docs/architecture.md](docs/architecture.md).

- Read [docs/development.md](docs/development.md) before running, testing or shipping anything: stages, sign-in and access, commands and the deviations.
- Don't hand-edit the generated data in `packages/core/src/**/generated/`: regenerate it ([docs/architecture.md](docs/architecture.md#data)). `spk.full.ts` is ~18 MB: never read it whole.
- Ask before pushing anything that changes the app clients, the accepted groups or the access check (`HandlerProxy`, `access.ts`).
