# Architecture

Albedo is a serverless SST app on AWS (`eu-west-1`, SST app name `Albedo2-2`): a static site, a REST API with one Lambda function per calculation, and a calculation library that carries its own data. It stores nothing.

## Components

| Component | Implementation | Code |
|---|---|---|
| Site | React Router SPA, built with Vite, served by `sst.aws.StaticSite` (S3 + CloudFront) at `albedoonline.com` (prod) or `<stage>.albedoonline.com` | `packages/web`, `infra/frontend.ts` |
| API | `sst.aws.ApiGatewayV1` (REST), every route behind a Cognito user-pool authorizer; stage-wide throttling of 1 request a second, burst 1 | `infra/api.ts` |
| Functions | One handler per route (1024 MB, 30 s; `dso-conjunctions` 2048 MB), each wrapped by `HandlerProxy`, which checks the app client and the user's group | `packages/functions` |
| Calculations | Pure TypeScript, no network or storage: JPL kernel readers, reference frames, ephemerides, altitude and visibility curves, extremum search for conjunctions | `packages/core` |
| Sign-in | The shared, hand-managed Cognito pool `AlbedoUserPool`; one app client per stage (`albedo-<stage>-web`) | `infra/api.ts`, `infra/stage.ts` |

## API

All routes are `GET`, take their parameters in the query string and answer JSON:

| Route | Page | Computes |
|---|---|---|
| `/api/states` | States | State vectors of a target body seen from an observer body over a time range, with a chosen light-time correction |
| `/api/ephemeris` | Ephemeris | Detailed ephemeris of a body over a time range (not for Earth) |
| `/api/altitudes` | Altitudes | Topocentric altitude of the Moon and planets over time, with solar events (sunrise to astronomical dusk) |
| `/api/visibility` | Visibility | When each object is above the horizon in dark-sky hours, day by day |
| `/api/separations` | Separations | Angular distance between two bodies over time |
| `/api/conjunctions` | Conjunctions | Close approaches between bodies |
| `/api/dso-conjunctions` | DSO conjunctions | Close approaches of bodies to deep-sky objects from OpenNGC |
| `/api/eclipses` | Eclipses | Solar and lunar eclipses seen from an observer location over a time range |

## Data

The functions bundle their data as generated TypeScript and JSON in `packages/core`:

| Data | Source | Generated file | Range |
|---|---|---|---|
| Planetary and satellite ephemerides (SPK) | NAIF kernels `de440`, `mar099`, `jup365`, `sat457`, `ura116`, `nep105`, `plu060` | `src/jpl/data/spk/generated/spk.full.ts` (~18 MB) | 2022-01-01 to 2027-12-31 |
| Body orientation and shape (PCK) | NAIF `pck00011.tpc` | `src/jpl/data/pck/generated/pck00011.ts` | — |
| Deep-sky objects | OpenNGC | `src/openNgc/data/generated/openNgcObjects.full.json` | — |

To regenerate: download the sources with `data/downloadNaifData.sh` and `data/cloneOpenNgc.sh` (the kernel downloads are commented out in the script: uncomment the ones needed), then `npm --prefix packages/core run jpl:generate` or `openNgc:generate`. The range of the ephemerides is set in `src/jpl/data/spk/spk.full.script.ts`.

## Access

API Gateway's authorizer accepts an ID token from any client of the shared pool, so `HandlerProxy` (`packages/functions/src/access.ts`) also requires this stage's app client and one of the accepted groups: `albedo` on prod; `albedo` and `albedo-test` (the test user) on `dev` and `int`. Who is let in, and how: [development.md](development.md#sign-in-and-access).

## Stages

`dev`, `int` and `prod`, identical apart from the domain and the accepted groups ([development.md](development.md#stages)). Prod is retained and protected.
