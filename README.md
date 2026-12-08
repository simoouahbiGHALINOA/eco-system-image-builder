# ECO-SYS System Image Builder

> A local starter for System Image Builder in systems, firmware, and binaries.

## What this repository is for

This repository is the ECO-SYS starting point for **System Image Builder**. Its focus is checking system or firmware manifest fields without changing a device. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The read-only demo validates a manifest name, semantic-version shape, and SHA-256 string format. It does not read or write BIOS settings, flash firmware, or verify a digest against a binary.

## What you will find

- `src/core.js` — tested domain helpers for the system validation demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A safe validation foundation for inventory and artifact metadata, suitable for extending with signed evidence and read-only sources.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Define trusted manifest sources and verification rules; keep device-changing operations out of this starter.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
