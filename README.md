# Visitor Photo Slideshow

A web app for a house with many visitors. Each guest scans a QR code at the entrance, enters their phone number, name and a selfie, and the photo appears on a display (a TV or a computer screen) straight away. New arrivals are shown first and marked "Just arrived". After that, the display keeps rotating through photos of past visitors, including a returning guest's earlier photos.

The owner gets an admin panel to hide or delete photos, pause the show, change timings, rotate the QR code and erase a guest's data, without needing a developer.

> **Deployed link:** none. The app was built and tested locally, and tested from a real phone through a Cloudflare quick tunnel. See [Known limitations](#known-limitations).

## Features

- **Guest flow (mobile web):** phone number, name (prefilled for returning guests), selfie via the front camera, preview with retake, success screen.
- **Live display (`/player`):** photo centred over a blurred copy of itself, crossfade, name caption, "Just arrived" badge, pushed live over Server-Sent Events.
- **Returning visitors:** identified by phone number (normalized to E.164). Their earlier photos stay in the rotation.
- **Admin panel (`/admin`):** dashboard (which screens are online and what each shows, Pause/Resume), photo grid with filters and bulk actions, guest list (rename, block, erase), settings, entrance QR code (view, print, rotate), password change.
- **Privacy and safety:** consent checkbox on first visit, EXIF/GPS stripped, originals never stored, rotating QR token, rate limits, file validation by magic bytes.

## Tech stack

| Layer | Choice |
|---|---|
| Language | TypeScript 5.9 (strict) everywhere |
| Repo | pnpm workspaces monorepo |
| Server | Node.js 20+, Fastify 5 |
| Database | SQLite (WAL) via better-sqlite3 + Drizzle ORM |
| Images | sharp (+ optional heic-convert) |
| Validation | zod (schemas shared between server and clients) |
| Guest + admin UI | React 19, Vite, Tailwind CSS v4 |
| Player | framework-free TypeScript + Vite |
| Live updates | Server-Sent Events with 30 s polling fallback |
| Tests | Vitest (server) |

Reasons for each choice are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Repository layout

```
apps/server   Fastify API, image pipeline, SQLite, SSE, static media
apps/web      React app: guest flow at "/" and admin at "/admin"
apps/player   Plain TypeScript slideshow page for the display
packages/shared   Types, zod schemas and constants used by all apps
```

## Setup and run

**Requirements:** Node.js 20 or newer, pnpm 9.

```bash
pnpm install
cp .env.example apps/server/.env        # Windows: copy .env.example apps\server\.env
pnpm dev
```

If `pnpm install` fails while building native modules (`better-sqlite3`, `sharp`):

```bash
pnpm install --ignore-scripts
pnpm rebuild better-sqlite3
```

`pnpm dev` starts three things:

| What | URL |
|---|---|
| API | http://localhost:3000 |
| Guest app | http://localhost:5173/?t=dev-token-1234 |
| Admin panel | http://localhost:5173/admin (first visit asks you to create the admin password) |
| Display (player) | http://localhost:5174/?tv=living-room (press `F` or double-click for fullscreen) |

Open extra player windows with other `tv=` names (for example `?tv=hall`) to simulate more screens.

### Demo in 2 minutes

1. Open the player in one window and go fullscreen. It shows the welcome message.
2. Open the guest link, enter a phone number and name, take a photo, submit.
3. The photo appears on the player within a moment with a "Just arrived" badge.
4. In the admin panel hide the photo (it disappears from the player), then show it again.
5. Try **Pause**, **QR rotate** (old link stops working) and **Erase guest**.

### Testing from a real phone

The camera needs HTTPS, so use a Cloudflare quick tunnel:

```bash
cloudflared tunnel --url http://localhost:5173
```

Open the printed `https://...` address on the phone and add `/?t=dev-token-1234`. For a real QR code, open Admin, then the QR tab, paste the tunnel address into "Guest site address" and print the code.

### Scripts

| Command | Purpose |
|---|---|
| `pnpm test` | server tests (Vitest) |
| `pnpm typecheck` | TypeScript check on all packages |
| `pnpm lint` | ESLint |
| `pnpm format` | Prettier |
| `pnpm build` | production build of web and player |

### Environment variables

Copy `.env.example` to `apps/server/.env`. All values in the example are placeholders. In production the server refuses to start with the default `TOKEN_PEPPER`.

| Variable | Default | Meaning |
|---|---|---|
| `NODE_ENV` | development | set `production` when deployed |
| `HOST`, `PORT` | , 3000 | server bind address and port |
| `DATABASE_PATH` | ./data/app.db | SQLite file |
| `MEDIA_DIR` | ./data/media | processed photos |
| `APP_TIMEZONE` | Asia/Kolkata | decides what counts as "today" |
| `TOKEN_PEPPER` | placeholder | secret used to hash QR tokens (min 16 chars) |
| `PUBLIC_URL` | | printed by the token script |
| `DEV_TOKEN` | dev-token-1234 | always-valid token, development only |
| `MAX_UPLOAD_MB` | 15 | upload size limit |
| `TRUST_PROXY` | false | set true behind a reverse proxy or tunnel |
| `RATE_LIMIT_ENABLED` | true | turn rate limits off only for debugging |

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md): stack reasons, data model, diagrams, privacy and concurrency design
- [ASSUMPTIONS.md](ASSUMPTIONS.md): every gap in the brief and how I filled it
- [AI_LOG.md](AI_LOG.md): key AI interactions and the mistakes the AI made
- [TESTING.md](TESTING.md): automated tests, results, and manual test plan

## Known limitations

Stated honestly; details and reasoning are in ASSUMPTIONS.md and ARCHITECTURE.md.

- **Not deployed.** Development servers only. `pnpm build` works for web and player, but serving the built files from Fastify or a reverse proxy is not set up.
- **Returning visitor's earlier photos** play as part of the general rotation, not as a dedicated replay right after their new upload.
- **No OTP.** Anyone who knows a phone number could upload under it. Mitigated by the QR token, rate limits and first-name-only lookup.
- **Retention cleanup job is not built.** The `retention_days` setting exists but nothing deletes old photos yet.
- **Concurrency:** single server process, no upload queue; two first-time submissions with the same new phone number at the same instant may return a 500 instead of a friendly error.
- **Player and playlist endpoints are unauthenticated** (they are meant for a trusted local network). Do not expose them publicly.
- **HEIC upload** code path exists but has not been tested with a real HEIC file.
