# Assumptions

The brief leaves several things open. Each gap I filled is listed here with the reason. Items marked **(my decision)** were explicitly chosen by me when the AI asked; the others were proposed during the build and kept.

## Identity and visitors

| # | Assumption | Why |
|---|---|---|
| A1 | **The phone number is the visitor's identity.** Stored in E.164 form (`+919876543210`) and unique per guest. | The brief only asks for a name, but names are not unique ("Rahul" visits twice, two different Rahuls visit once). A phone number is something every guest has and can type in seconds. |
| A2 | **No OTP verification; phone entry is trust-based. (my decision)** | OTP by SMS in India needs DLT registration and costs money, which is out of scope for a small house app. The risk (someone typing another person's number) is reduced by other measures: QR token, rate limits, first-name-only lookup. It is listed as a limitation. |
| A3 | **Default country is India (+91)**, with a small country-code picker. | The scenario is an Indian household; the picker keeps visitors from abroad possible. |
| A4 | **Max name length is 60 characters.** | Long enough for real names, short enough to fit the caption on the screen. |
| A5 | **One photo per submission.** A guest can submit again for another photo. | The brief says "photos" but does not give a number. One per submission keeps the flow short on a phone. |
| A6 | **Same-day repeat uploads add a photo, up to 3 per guest per local day. (my decision)** Next day starts a new visit. | "Replace" would throw away a photo the guest liked; unlimited adds would let one person flood the screen. 3 is a middle ground and is editable in settings. |
| A7 | **"Today" uses `APP_TIMEZONE`**, default `Asia/Kolkata`. | The server may run in another timezone, so the day boundary must be fixed explicitly. |
| A8 | **Deleting a photo also deletes its visit**, which frees that guest's daily quota. | Keeps the data model simple (one visit has one photo) and lets the admin correct a mistake. |

## Entry and access

| # | Assumption | Why |
|---|---|---|
| A9 | **Entry is by QR code at the entrance** carrying a rotating token (daily by default; weekly or manual in settings). No app install. | Fastest way for a guest to reach the form, and the token limits uploads to people who were physically at the entrance. |
| A10 | **A `DEV_TOKEN` works in development only.** The server refuses to start in production with the default `TOKEN_PEPPER`. | Makes local testing easy without leaving a permanent backdoor in production. |
| A11 | **Supported browsers:** modern mobile Chrome and Safari. If the camera is unavailable or denied, a file input with `capture` is the fallback. | `getUserMedia` needs a secure context and a recent browser; the fallback keeps the flow usable. |
| A12 | **English only.** | Not required by the brief; avoids translation work. |

## Display and slideshow

| # | Assumption | Why |
|---|---|---|
| A13 | **The "TV" is a browser page on a laptop or monitor.** No real TV hardware. | This is a learning project and I have no signage hardware. An earlier plan for LG webOS signage panels was dropped for this reason; the player is plain modern JavaScript. |
| A14 | **"Specific duration":** a new arrival is featured ("Just arrived") for `featured_minutes` (default 30), and each slide lasts `slide_seconds` (default 10). Both are editable in admin. | The brief says "a specific duration" without a number; two settings cover both interpretations (how long a slide stays, how long a new photo is prioritised). |
| A15 | **Each screen rotates independently**, but all screens react to a new arrival at once. No synchronised mode. | Simpler, and screens in different rooms do not need to match. |
| A16 | **Previous photos play through the general rotation.** A returning visitor's old photos appear because all approved photos are in the pool, not as a dedicated replay right after the new upload. | This is the part of the brief I only partly satisfy. A small server change (feature the guest's earlier photos when a new one is approved) would close it; see limitation G1 in ARCHITECTURE.md. I am recording it as an assumption and a limitation rather than hiding it. |
| A17 | **Pause hides all photos and shows the welcome message** (it does not freeze the current photo). | Freezing would leave one guest's face on screen indefinitely; hiding is the safer behaviour for a privacy-sensitive display. |
| A18 | **Quiet hours are on by default, 00:00 to 07:00**, black screen, using the screen's own clock. | Protects the display from running all night and avoids burn-in. |
| A19 | **Photos are shown with a blurred copy as background** and captions kept inside a 5% safe area. | Selfies are portrait and screens are landscape; this avoids black bars and edge cropping. |

## Images and limits

| # | Assumption | Why |
|---|---|---|
| A20 | **Upload limit 15 MB** (`MAX_UPLOAD_MB`), 1 file, small text fields. The browser first downsizes photos to at most 1600 px. | Phone photos are often several MB; downsizing saves mobile data and the server limit stops abuse. |
| A21 | **Output is always a JPEG, at most 1920x1080, never upscaled.** Originals are discarded. | Every screen can show a JPEG; throwing away the original means no GPS or other metadata can leak later. |
| A22 | **HEIC is best-effort** through an optional library. | Phones normally convert to JPEG when using the camera; the HEIC path is a fallback for gallery uploads and is untested. |

## Privacy, consent and data

| # | Assumption | Why |
|---|---|---|
| A23 | **Consent is a required checkbox on a guest's first visit**: "My photo and name may be shown on screens in this house." It is stored once per guest with a timestamp. | Photos are displayed publicly, so consent must be explicit and provable. The wording is my draft and was **not legally reviewed**; India's DPDP Act was used as the reference. |
| A24 | **Only name, phone number and photo are collected.** Phone numbers are visible only in the admin panel. | Data minimisation. |
| A25 | **Withdrawing consent goes through the admin** ("Erase all data" for a guest). Guests cannot delete themselves. | Needs no guest login. A self-service option is future work. |
| A26 | **Moderation is off by default**: photos show immediately and the admin can hide them quickly. An "approve first" switch exists. **(my decision)** | A house guest list is trusted and instant display is the point of the app. |
| A27 | **Retention is a stored setting (`retention_days`, default 365) only.** The cleanup job is not built. | Out of time; documented as a limitation instead of claiming it works. |
| A28 | **Phone numbers are stored in plain E.164, and the current QR token is stored in clear** (so admin can redisplay it). | Needed to look guests up and to show the QR; acceptable for a single-house, single-admin system. Hashing the QR token for lookups is already done. |

## Admin and infrastructure

| # | Assumption | Why |
|---|---|---|
| A29 | **One admin account, password only, no roles.** The first visit to `/admin` creates it. | The owner is the only operator. |
| A30 | **Passwords are hashed with scrypt (Node built-in), not argon2.** | argon2 needs a native build that failed on my Windows machine; scrypt is built in and is a sound password hash. |
| A31 | **Admin and player endpoints are meant for a trusted local network.** In a real deployment only the guest paths would be exposed publicly. | The player needs no login so a TV can run it unattended. |
| A32 | **SQLite, one server process, no upload queue.** | One house means low volume; SQLite is zero-ops, and its serialized writes make the daily-limit check safe. Would move to Postgres and a queue if the scale grew. |

## Decisions the AI asked me about

During the build the AI asked three questions it could not safely guess: same-day photos (A6), moderation (A26) and OTP (A2). I answered each; everything else above was filled in and is recorded here so it can be questioned.
