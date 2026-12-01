# Architecture

## 1. Overview

A guest scans a QR code, submits a name, phone number and selfie from a phone. A Fastify server validates and re-encodes the image, stores it, and pushes an event to every open display page. The display (player) shows the new photo next, then continues rotating through past photos. An admin panel lets the owner moderate and configure everything.

```mermaid
flowchart LR
  Phone["Guest phone (React app, camera)"] -- "HTTPS via tunnel: /api/entry, /api/guest, /api/visits" --> API
  Admin["Admin browser (/admin)"] -- "cookie session: /api/admin/*" --> API
  Player["Player page(s) /?tv=id"] -- "GET playlist, POST heartbeat, SSE events" --> API
  API["Fastify API"] --> DB[("SQLite WAL")]
  API --> Media[("media/yyyy/mm/uuid.jpg + thumb")]
  API -. "new-photo, playlist-changed, settings-changed, reload" .-> Player
  Player -- "GET /media/*" --> Media
```

### Upload sequence

```mermaid
sequenceDiagram
  participant P as Guest phone
  participant S as Fastify server
  participant D as SQLite + media folder
  participant T as Player (display)
  P->>S: POST /api/guest/lookup {phone, token}
  S-->>P: {known, firstName?}  (failure is non-fatal)
  P->>P: take selfie, downscale to 1600 px JPEG
  P->>S: POST /api/visits (multipart)
  S->>S: validate fields, token, settings, blocked, consent, daily limit
  S->>S: processImage (magic bytes, orient, resize, strip EXIF)
  S->>D: write files, then DB transaction (re-check limit, upsert guest, insert visit + photo)
  S-->>T: SSE new-photo
  S-->>P: 201 {status, name, thumbUrl, remainingToday}
  T->>S: re-fetch playlist, show new photo next
```

## 2. Stack and reasons

| Layer | Choice | Reason |
|---|---|---|
| Language | TypeScript 5.9, strict | One language for server, UIs and player; types and schemas shared between them |
| Repo | pnpm workspaces monorepo | The `shared` package is used by all three apps |
| Server | Node 20+ (tested on 22), Fastify 5 | Fast, schema-friendly, good plugins for multipart, static files, rate limiting, cookies |
| Database | SQLite (WAL) via better-sqlite3 + Drizzle | One house, low volume, no database server to run; synchronous writes serialize naturally |
| Images | sharp (+ optional heic-convert) | Fast decode, resize and re-encode; strips metadata |
| Validation | zod | The same rules run on the server and in the clients |
| Phone numbers | libphonenumber-js/min | E.164 normalization, default country IN |
| Guest and admin UI | React 19, Vite, Tailwind v4, self-hosted Plus Jakarta Sans | Mobile-first, dark design tokens, no external font requests |
| Player | Framework-free TypeScript + Vite | About 3 kB gzip; runs on weak display hardware |
| QR drawing | `qrcode` package in the browser | No server-side image work |
| Live updates | Server-Sent Events + 30 s polling fallback | Updates only go server to screen, so SSE is enough and simpler than WebSockets |
| Admin auth | scrypt (node:crypto) + session cookie | Built into Node; avoids the argon2 native build that failed on Windows |
| Tests | Vitest | Fast, TypeScript-native |
| Quality | ESLint (flat config) + Prettier | Consistent code |
| Phone testing | Cloudflare quick tunnel | Phones need HTTPS for the camera |

## 3. Data model

```mermaid
erDiagram
  guests ||--o{ visits : has
  visits ||--|| photos : produces
  admins ||--o{ sessions : has
  guests { int id PK  text phone_e164 UK  text name  int consent_at  bool blocked  int created_at  int updated_at }
  visits { int id PK  int guest_id FK  int visited_at }
  photos { int id PK  int visit_id FK  text file_path  text thumb_path  int width  int height  text status  int featured_until  int created_at }
  settings { text key PK  json value }
  tvs { text id PK  text label  int last_seen_at  int last_photo_id  text user_agent }
  admins { int id PK  text password_hash  int created_at }
  sessions { text id PK  int admin_id FK  int expires_at }
  tokens { int id PK  text token_hash UK  int valid_from  int valid_to }
```

Notes:

- All timestamps are epoch milliseconds. Foreign keys use `ON DELETE CASCADE`: deleting a guest removes their visits and photos; deleting a visit removes its photo.
- `photos.status` is `pending`, `approved` or `hidden` (CHECK constraint). Indexes: `visits(guest_id, visited_at)` and `photos(status, created_at)`.
- `tokens` store only an HMAC-SHA256 hash of each QR token (keyed with `TOKEN_PEPPER`). `sessions.id` is the SHA-256 of the cookie value.
- `settings` is key to JSON value (slide seconds, featured minutes, moderation, pause, quiet hours, and so on). It also holds `qr_current`, the current token in clear so the admin page can show it again.
- Migrations are hand-written TypeScript (`migrations.ts`), tracked in a `_migrations` table, and run on startup.

## 4. Design for the three required topics

### 4.1 How a returning visitor is identified

- The visitor's **phone number** is their identity, normalized to E.164 and unique in `guests`.
- On the phone step the app calls `POST /api/guest/lookup`. If the number is known, the name is prefilled with the **first name only** and the screen says "Welcome back".
- A same-day return adds another photo (max 3 per day). A later day creates a new visit.
- **Weakness, chosen on purpose for v1:** there is no OTP, so someone could type another person's number. Mitigations: a valid QR token is needed for lookup and upload, lookups are limited to 5 per minute per IP, only the first name is returned, and blocked guests look like unknown ones.

### 4.2 Privacy and consent

- First-time guests must tick: "My photo and name may be shown on screens in this house." The server rejects the upload with `consent_required` otherwise and stores `consent_at`.
- EXIF metadata (including GPS) is stripped. Originals are never stored; only a re-encoded display JPEG and a thumbnail.
- Only name, phone and photo are collected; the phone number is visible only in the admin panel.
- **Erase:** the admin can delete a guest, which removes their rows and files. **Block** hides their photos and refuses new uploads. **Pause** hides every photo instantly. An "approve first" moderation switch is available.
- Photos are served from unguessable UUID paths.
- India's DPDP Act was the reference for the consent notice and erasure. The wording has not been legally reviewed.

### 4.3 File validation, size limits and simultaneous uploads

**Validation**

- The real file type is read from **magic bytes** (JPEG, PNG, WebP, HEIC brands), never from the extension or client-sent MIME type. Anything else gets `422 unsupported_image`.
- Upload limit: `MAX_UPLOAD_MB` (default 15), one file, at most 10 fields, 2 KB per text field. Larger uploads get `413 too_large`.
- sharp's `limitInputPixels` is 120 million, a guard against decompression bombs. Corrupt or truncated images fail with a clean error.
- Output: auto-orient from EXIF, fit inside 1920x1080 with no upscaling, flatten transparency onto black, progressive JPEG quality 82, plus a 400 px thumbnail.
- The browser also downsizes photos to at most 1600 px before upload to save mobile data.

**Rate limits (per IP):** `/api/visits` 10 per minute, `/api/guest/lookup` 5 per minute, admin login and setup 5 per minute.

**Simultaneous uploads**

- One Node process. better-sqlite3 is synchronous, so database writes are serialized; WAL mode and `busy_timeout=5000` help.
- The daily-limit check runs once cheaply before image processing and again **inside the DB transaction**, so two parallel uploads from the same guest cannot both pass the limit.
- Image processing is asynchronous (sharp uses the libuv thread pool), so several uploads are processed in parallel. Uploads are buffered in memory (up to 15 MB each).
- If the DB transaction fails, the files already written are deleted.
- No queue exists. See limitation G3.

## 5. Live display (player)

- Priority of modes: paused, quiet hours, empty, slides.
- Layout: photo centred over a blurred, darkened copy; opacity-only crossfade; caption with name, optional date and a "Just arrived" badge inside a 5% safe area; the caption side alternates and a slow drift reduces burn-in.
- Selection: photos whose `featuredUntil` is in the future (server clock corrected) are chosen with probability `featured_ratio`, least recently shown first; otherwise a shuffle with no repeats until every photo has been shown. A `new-photo` event puts the newcomer at the front of the queue.
- Sync: SSE with automatic reconnect, plus polling every 30 s. The last playlist is cached in localStorage and a small amber dot shows when the server is unreachable.
- Housekeeping: heartbeat every 60 s and on slide changes; reload if no slide change for 180 s; nightly reload at 04:00.

## 6. API summary

Errors always look like `{error: <code>, message}`.

| Group | Endpoints |
|---|---|
| Public | `GET /api/health`, `GET /api/entry/validate?t=`, `POST /api/guest/lookup`, `POST /api/visits` (multipart), `GET /media/*` |
| Player (local network) | `GET /api/player/playlist?tv=`, `POST /api/player/heartbeat`, `GET /api/player/events` (SSE: `new-photo`, `playlist-changed`, `settings-changed`, `reload`) |
| Admin (cookie session; non-GET needs header `x-requested-with: admin`) | `me`, `setup`, `login`, `logout`, `password`, `settings`, `overview`, `photos` (list, patch, delete, bulk), `guests` (list, patch, delete), `qr`, `qr/rotate`, `tvs`, `tvs/:id/reload` |

**Admin security:** scrypt (N=16384, r=8, p=1) with a random salt; session cookie is httpOnly, SameSite=Strict, Secure in production, valid 7 days; changing the password signs out other sessions; a login attempt with no account still runs a hash to avoid a timing difference.

**QR tokens:** 24 random bytes, base64url. Rotating invalidates all older tokens. Rotation is lazy (it happens when the admin opens the QR page after expiry).

## 7. Known gaps

| ID | Gap | Impact / plan |
|---|---|---|
| **G1** | A returning visitor's earlier photos play only in the general rotation, not as a dedicated replay with their new upload | Partly meets the brief. Fix: when a photo is approved for a guest with earlier approved photos, also set `featured_until` on those, emit `playlist-changed`, add a test |
| G2 | No deployed link; production serving of the built web and player is not set up | `pnpm build` works; would need static serving from Fastify or Caddy/Nginx plus a host |
| G3 | No upload queue; a new guest submitting the same new number twice at the same instant can hit the unique constraint and get a 500; no automated concurrent-upload test | Needs a friendly error and a concurrency test |
| G4 | Retention cleanup job missing | Data is kept despite the `retention_days` setting |
| G5 | Phone numbers stored in plain E.164; current QR token stored in clear | Acceptable for one house; hash or encrypt for a real deployment |
| G6 | Playlist and media endpoints are unauthenticated (the playlist reveals names) | Fine on a LAN; do not expose publicly |
| G7 | No OTP, so number impersonation is possible | Add OTP if needed |
| G8 | First-run admin setup is open until a password exists | Create the admin immediately after install |
| G9 | HEIC path untested; camera tested with a fake camera and one real phone | See the manual test plan in TESTING.md |
| G10 | No frontend unit tests | UI was checked by browser end-to-end runs and a manual phone test |
| G11 | Consent withdrawal only through the admin | Self-service deletion is future work |
