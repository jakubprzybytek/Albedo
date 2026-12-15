# Albedo

Astronomy calculations for an observer on Earth, at https://albedoonline.com: where the Moon, the planets and their moons are (states and ephemerides), how high they climb over a night (altitudes), when they can be seen (visibility), how close they come to each other and to deep-sky objects (separations, conjunctions), and eclipses. For signed-in users only.

## How it works

```
browser ── CloudFront ── S3: the site (React Router SPA, packages/web)
   │
   └── API Gateway REST (Cognito authorizer, throttled) ── Lambda per route (packages/functions)
                                                                └ packages/core: ephemerides from bundled JPL kernels and the OpenNGC catalogue
```

The API computes everything on request from data bundled into the functions; Albedo stores nothing. Details: [docs/architecture.md](docs/architecture.md).

## Layout

| Folder | What it holds |
|---|---|
| `packages/core` | The astronomy: JPL kernel readers and ephemerides (`jpl/`), coordinates, maths and the calculations behind each page (`astro/`), the deep-sky catalogue (`openNgc/`), and the generated data |
| `packages/functions` | One Lambda handler per API route, behind a shared access check (`HandlerProxy.ts`) |
| `packages/web` | The site: React Router pages per calculation, Cognito sign-in, Playwright E2E tests |
| `data/` | Scripts that download the source data (NAIF kernels, OpenNGC) before regenerating `packages/core`'s data |
| `infra/`, `sst.config.ts` | The SST stack (`infra/stage.ts`: what differs per stage) |

## Documentation

- [docs/architecture.md](docs/architecture.md): components, the API, the data and how it is generated, access
- [docs/development.md](docs/development.md): stages, sign-in and access, running locally, tests, delivery, deviations
- [docs/stories/](docs/stories/): [1 migrate to SST 4](docs/stories/1-migrate-to-sst4.md), [2 planet altitude](docs/stories/2-planet-altitude.md), [3 planet visibility](docs/stories/3-planet-visibility.md), each with its plan
- [infra/github/README.md](infra/github/README.md): the deploy role and its policies
- `packages/core/src/jpl/`: [paralaxCorrection.md](packages/core/src/jpl/paralaxCorrection.md) and the [ephemeris accuracy tests](packages/core/src/jpl/test/README.md) against JPL Horizons

## Status

Live at https://albedoonline.com; every push to `main` goes through `int` to `prod`. Open items:

- The bundled planetary ephemerides cover 2022-01-01 to 2027-12-31: dates outside that range can't be computed. Extending them means regenerating `spk.full.ts` ([docs/architecture.md](docs/architecture.md#data)) before the end of 2027.
