# DataStream API Docs

A modern, single-file HTML rebuild of the VeloX Data DataStream API documentation. Replaces the legacy 38-page PDF at `velox-data-llc.s3-us-west-2.amazonaws.com/api/documentation.pdf`.

**View locally:** open `index.html` in any browser. No build step required.

## What's inside

- **Getting Started** — overview, quickstart (Node / Python / cURL), client libraries, environments
- **Authentication** — `POST /public/auth`, practices listing
- **Bulk Sync — DataStream** — `POST /private/datastream`, delta tokens, dependency-ordered delivery diagram, versioning
- **GraphQL** — full schema reference: query / mutation / objects / inputs / interfaces / enums / scalars
- **Webhooks & Events** — long-poll stream + signed outgoing webhooks (with verify snippets)
- **Real-time Direct** — live PMS endpoints, with Dentrix-only and Denticon-only sections clearly tagged
- **Collections** — all 34 collections grouped (Administrative · Patients & Clinical · Providers & Scheduling · Treatments · Financial), expandable, with FK relationships and protected-data markers
- **Reference** — data type mappings, error codes, rate limits, protected-data policy, changelog

## Features

- Dark/light theme toggle (dark by default, matches veloxdata.co)
- Cmd/Ctrl-K search across endpoints, collections, fields
- Tabbed code samples (Node / Python / cURL) with copy buttons
- Sticky right-rail TOC with scrollspy
- PMS-specific tags (Dentrix / Denticon / Opendental / Eaglesoft) inline
- Two-pane endpoint layout (prose left, code right) on wide screens
- Mobile-responsive (hamburger nav, stacked code panels)

Self-contained: Tailwind via CDN, Google Fonts (Sora / Inter / JetBrains Mono), all CSS/JS inline.
