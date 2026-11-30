<p align="center">
  <img src="public/brand/mark.svg" alt="" width="64" height="64">
</p>

<h1 align="center">şarj.ist</h1>

<p align="center">
  <strong>Every registered EV charging station in Türkiye, on one fast map.</strong><br>
  17,000+ stations across all 81 provinces, refreshed daily from the national energy regulator's registry.
</p>

<p align="center">
  <a href="https://sarj.ist"><strong>sarj.ist</strong></a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/data-pipeline.md">Data pipeline</a> ·
  <a href="docs/design.md">Design spec</a> ·
  <a href="docs/deployment.md">Deployment</a>
</p>

<p align="center">
  <a href="https://github.com/OnurCem/sarj.ist/actions/workflows/ci.yml"><img src="https://github.com/OnurCem/sarj.ist/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://github.com/OnurCem/sarj.ist/actions/workflows/production-monitor.yml"><img src="https://github.com/OnurCem/sarj.ist/actions/workflows/production-monitor.yml/badge.svg" alt="Production monitor status"></a>
  <img src="https://img.shields.io/badge/Astro-static%20site-BC52EE?logo=astro&logoColor=white" alt="Astro">
  <img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
</p>

<p align="center">
  <img src="docs/images/desktop.jpg" alt="şarj.ist desktop view: station search and filters beside a clustered map of Türkiye" width="72%">
  &nbsp;
  <img src="docs/images/mobile.jpg" alt="şarj.ist mobile view: İstanbul stations on the map with the station list below" width="22%">
</p>

## Overview

şarj.ist is a Turkish electric-vehicle charging station directory. It presents charging locations on an interactive map and provides searchable city, operator, and station pages with connector type, power, socket count, access type, and address information.

Behind the map, a scheduled pipeline fetches the official EPDK registry, rejects suspicious snapshots, rebuilds tens of thousands of static pages, deploys them to Cloudflare, and smoke-tests the result before it is accepted. An independent monitor checks the public site every hour.

## How it's built

**Frontend**

- Map-first interface built with Astro and plain JavaScript on Leaflet: marker clustering for 17k+ points, viewport-aware counts, search across province, district, station, and operator, AC/DC and operator filters, and geolocation-based sorting — no frontend framework runtime.
- Hand-built, accessible custom select menus with keyboard navigation, searchable option lists, and selected-state semantics ([`CustomSelect.astro`](src/components/CustomSelect.astro), [`custom-select.js`](src/scripts/custom-select.js)).
- Responsive layout that changes interaction model, not just size: a fixed sidebar on desktop, a map preview with an expandable full-screen map and focus-contained detail sheets on mobile.
- Accessibility: charging type is never conveyed by color alone, documented contrast ratios, reduced-motion support, and status messages for location and map failures ([design spec](docs/design.md)).
- Visual identity: logo mark, wordmark, and a dark palette with a single electric-yellow accent, defined as design tokens in [`theme.css`](src/styles/theme.css).

**Data and backend**

- A guarded API client that honors EPDK's one-request-per-hour limit by recording each attempt before it is made and never retrying automatically ([`epdk-client.mjs`](scripts/lib/epdk-client.mjs)).
- An adapter that converts the provider's response into a stable internal model, so the UI never depends on the upstream schema ([`epdk-adapter.mjs`](scripts/lib/epdk-adapter.mjs)).
- Atomic imports with quality gates on record counts, required fields, coordinates, and duplicate IDs; station removals and socket-count reductions are published only after repeated evidence ([`reconcile-stations.mjs`](scripts/lib/reconcile-stations.mjs)).
- Stable station URLs across upstream renames, maintained through slug aliases.

**DevOps and reliability**

- GitHub Actions pipeline: restore private state from Cloudflare R2 → fetch → validate → build → check static-asset limits → deploy → smoke-test → only then persist the new state. A failed run leaves the previous deployment untouched.
- Hourly production monitor and a public [`/health.json`](https://sarj.ist/health.json) endpoint exposing data freshness and the deployed commit.
- No database or application server at runtime: the whole product is static files on the edge.
- Node's built-in test runner covers the API client, import and reconciliation, presentation logic, and search visibility rules.

**SEO**

- Statically generated pages for 81 provinces, their districts, operators, and every individual station, with canonical URLs, breadcrumb structured data, and split sitemaps.
- Indexing work is driven by Search Console evidence and documented in [`docs/`](docs/search-indexing-plan.md).

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | Astro 7, TypeScript, vanilla JavaScript, CSS custom properties |
| Maps | Leaflet, Leaflet.markercluster, OpenStreetMap tiles |
| Data | Node.js scripts, EPDK web service, JSON bundles per province |
| Hosting | Cloudflare Workers Static Assets, Cloudflare R2 |
| CI/CD | GitHub Actions (CI, daily refresh and deploy, hourly monitor) |
| Testing | `node:test` |

## Architecture

```mermaid
flowchart LR
  EPDK[(EPDK registry API)] -->|1 guarded request| Fetch[Fetch + validate]
  R2[(Cloudflare R2<br/>private state)] -->|restore| Fetch
  Fetch --> Reconcile[Normalize + reconcile<br/>quality gates]
  Reconcile --> Build[Astro static build<br/>81 provinces · 17k+ stations]
  Build --> Deploy[Cloudflare Workers<br/>Static Assets]
  Deploy --> Smoke[Smoke tests]
  Smoke -->|pass| R2
  Monitor[Hourly monitor] -.->|/health.json| Deploy
  User((Driver)) --> Deploy
```

Read more in [the architecture overview](docs/architecture.md).

## Data source

Station metadata comes from the charging-station web service operated by Türkiye's Energy Market Regulatory Authority (Enerji Piyasası Düzenleme Kurumu, EPDK):

`https://apigateway.epdk.gov.tr/sarjIstasyonlari/`

The network client fetches EPDK's response and the importer converts it into the application's stable internal format. Quality checks cover record counts, required fields, coordinates, duplicate IDs, station removals, and socket-count reductions.

EPDK data describes registered charging stations; it does not provide real-time charger availability, pricing, or operational status. şarj.ist is not an official EPDK service and does not imply affiliation with or endorsement by EPDK.

The project does not require a downloaded EPDK response for local development. A clean clone automatically uses the small illustrative dataset in `data/stations.sample.json`. Production refreshes fetch EPDK data through the guarded web-service client during the data-refresh process.

EPDK snapshots are intentionally not stored in this GitHub repository. Temporary responses, normalized station data, import history, and reconciliation state are ignored by Git.

See [the data pipeline documentation](docs/data-pipeline.md) for the response contract, one-request-per-hour protection, import commands, and publication gates.

## Features

- Responsive Turkish interface with a nationwide clustered map and station-list views across all available provinces.
- Search by province, district, station name, and operator; typing a province moves the map without requiring the dropdown.
- A Turkey-wide default view whose clusters and viewport counts include stations from every visible province.
- Optional browser geolocation that focuses the map and sorts nearby stations by distance.
- AC/DC, operator, and private-access filters.
- Static pages for cities and individual stations.
- Canonical metadata, sitemap, and robots directives.
- Keyboard focus styles, reduced-motion support, and map error states.
- Optional province selection with URL-addressable focus views; the nationwide map keeps neighboring provinces visible.
- Visible EPDK attribution and refresh date when production data is loaded.
- Station location links that open Android map apps with a native location intent.
- Public aggregate health metadata and hourly production monitoring with EPDK data-freshness checks.

The home map opens with a Turkey-wide overview. Map tiles are provided by OpenStreetMap, and web fonts are loaded from Google Fonts; those resources require an internet connection.

## Run locally

Use Node.js 22.12 or newer. Node.js 24 is used in continuous integration.

```sh
npm install
npm run dev
```

Open the local address printed by Astro. When no local EPDK snapshot exists, the preparation step creates `data/stations.json` from the tracked sample dataset.

## EPDK refresh

The EPDK service permits only one request per hour. The complete guarded network fetch and import is:

```sh
npm run sync:epdk
```

The fetcher records the attempt before contacting EPDK, refuses another request within one hour, and never retries automatically. The subsequent import is atomic: a failed quality gate leaves the current generated dataset unchanged.

Importing a previously saved response is supported for schema development and incident recovery, but it is optional and is not required to run the project:

```sh
npm run import:epdk -- --input path/to/epdk-response.json --min-count 10000
```

## Useful commands

- `npm run dev` — prepare local data and start the development server.
- `npm test` — run the EPDK client, adapter, import, and reconciliation tests.
- `npm run validate:data` — validate the active normalized station dataset.
- `npm run prepare:data` — generate the nationwide map bundle, city manifest, and regional bundles.
- `npm run build` — validate data, generate bundles, and build the static site into `dist/`.
- `npm run fetch:epdk` — make one guarded request to the EPDK service.
- `npm run import:epdk` — normalize and reconcile a previously saved response.
- `npm run monitor:production` — verify the public site and reject EPDK data older than 48 hours without contacting EPDK.

GitHub Actions runs tests and the production build for pushes and pull requests. The production workflow restores private reconciliation state from Cloudflare R2, performs one guarded EPDK refresh, deploys a complete Cloudflare Workers Static Assets build, and updates private state only after the deployed data passes smoke tests. It does not commit or upload station snapshots to GitHub.

See [the production deployment guide](docs/deployment.md) for Cloudflare resources, GitHub environment configuration, recovery behavior, and local dry-run commands.

## Project structure

- `src/pages/` — home, city, district, operator, station, health, and sitemap routes.
- `src/data/stations.ts` — typed application-facing station model.
- `scripts/lib/epdk-adapter.mjs` — EPDK response normalization.
- `scripts/lib/epdk-client.mjs` — guarded network client and response validation.
- `scripts/import-epdk.mjs` — atomic import and reconciliation command.
- `data/stations.sample.json` — illustrative development fixture.
- `docs/architecture.md` — current application and delivery architecture.
- `docs/design.md` — final product, interaction, and visual design specification.
- `docs/data-pipeline.md` — EPDK ingestion and reconciliation behavior.
- `docs/deployment.md` — Cloudflare and GitHub Actions operations.

## License

The source code is released under the [MIT License](LICENSE). Station data is published by EPDK; map data © OpenStreetMap contributors.
