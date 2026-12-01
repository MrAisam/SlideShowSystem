# AI Log

I used Claude to plan, build and test this project. This log records the interactions that shaped it, including where the AI was wrong, **who noticed**, and how it was fixed. Where the AI caught its own mistake, I say so.

## Summary

| # | Interaction | Type |
|---|---|---|
| 1 | Brief: "tackle the underlying problems first" | Direction |
| 2 | "Ask me before assuming" | Direction |
| 3 | Windows install failure | **AI was wrong** (I caught it) |
| 4 | "Run it on our device as if it was the TV" | Simplicity decision |
| 5 | Build the player and admin together | Direction + **AI mistake** (AI caught it) |
| 6 | Dependencies silently not recorded | **AI mistake** (AI caught it) |
| 7 | Rate limit returned 500 instead of 429 | **AI mistake** (a test caught it) |
| 8 | Real phone test through a tunnel | My verification |

---

## 1. Brief: tackle the underlying problems first

**Prompt (summary):** I described the scenario (a big house, guests photographed on arrival, photos shown on the TVs, QR and web app) and asked the AI to work out the underlying problems first, such as image-format compatibility and whether the TVs could really show the images, before building anything.

**What happened:** The AI produced a planning document (`PROJECT_CONTEXT.md`) with the stack, data model, image pipeline (always re-encode to JPEG), privacy design (consent, rotating QR token, rate limits) and a hardware test plan for webOS signage.

**My decision:** I kept the architecture and the privacy design. I later dropped the hardware part (see 4).

## 2. "Ask me before assuming"

**Prompt (summary):** I asked the AI to generate the project from the context document, and to ask me first about anything that needed confirming.

**What happened:** The AI asked three blocking questions: same-day repeat photos, moderation, and OTP. I chose: add up to 3 photos per day, auto-show with a quick hide, no OTP. The AI defaulted the rest and I recorded them in ASSUMPTIONS.md.

**Why it matters:** Those three choices change real behaviour (quota, who can block photos, how easy impersonation is), so they had to be mine, not the AI's.

## 3. Windows install failure: the AI's diagnosis was wrong

**What I did:** I pasted the real error from `pnpm install` on my Windows machine, where `better-sqlite3` failed to build.

**What the AI got wrong:** It said my Node version was too new and told me to switch versions with `nvm`, which I did not have installed.

**How I noticed:** I ran `node -v` as asked and showed it was **v22.19.0**, the same version the AI had used when it tested the project. So the diagnosis could not be right. **I caught this with evidence from my machine; the AI did not catch it itself.**

**How it was fixed:** The AI changed approach: install with `--ignore-scripts`, fetch the prebuilt binary, then check it loads with a one-line `node -e` test. Later I hit `vite is not recognized`. That was caused by an interrupted install plus moving the project folder, which breaks pnpm's links. The fix was to delete every `node_modules` folder and reinstall in the final location. I also had the AI replace `argon2` (native build) with Node's built-in `scrypt` for passwords (ASSUMPTIONS A30).

**Lesson:** Ask for the evidence (versions, exact error) before accepting a diagnosis.

## 4. My own design decision: no real TV

**Prompt (summary):** "Since this is just a learning project we won't need the TV display part; we can run it on our device as if it was the TV."

**Result:** The AI dropped the webOS spike test, the legacy browser build and the signage settings. The player became a plain browser page that runs fullscreen on a laptop or monitor (ASSUMPTIONS A13). This simplified the project a lot while still meeting the brief ("a smart TV or computer display").

## 5. Build the player and admin together: heartbeat bug

**Prompt (summary):** "Finish the slide player and admin side at once; once built provide me the method to access both."

**Result:** The AI built the player app, the full admin panel, the admin and player APIs, 20 new tests and a browser end-to-end run.

**What the AI got wrong:** It first made the player report its current photo only every 15 seconds. A screen that started empty and got its first photo soon after could wait up to a minute before reporting, so the dashboard showed a blank thumbnail.

**How it was noticed:** **The AI noticed**, by looking at a dashboard screenshot from its browser test (empty thumbnail) and reasoning about the throttle.

**Fix:** The player now also reports immediately when its last report had no photo. The end-to-end test was extended to check that a thumbnail appears.

## 6. Dependencies silently not recorded

**What happened:** In the build environment a `pnpm add` command failed because `better-sqlite3` tried to compile natively, and `package.json` ended up listing only the workspace package.

**How it was noticed:** **The AI noticed** by checking `package.json` after the command instead of trusting the output.

**Fix:** Re-add with `--ignore-scripts`, fetch the prebuilt binary separately, and confirm the module loads. This is the same problem that later showed up on my machine (see 3), which is why the install notes in the README exist.

## 7. Rate limit returned HTTP 500, not 429

**What the AI got wrong:** The rate-limit plugin's error builder returned a body without a `statusCode`, and the app's error handler treated it as an unknown error, so too many lookups gave a 500.

**How it was noticed:** **An automated test caught it.** The test sends 7 lookups and expects the 6th to be 429.

**Fix:** Add `statusCode: 429` and a branch in the error handler. In the same session a different test failed because the **test** was wrong, not the code: it used the wrong sharp API to set EXIF orientation. Fixing the test (`withMetadata({orientation: 6})`) confirmed the pipeline was fine.

## 8. Real phone test through a tunnel

**What I did:** I started a Cloudflare quick tunnel, opened the link on my phone, allowed the camera, took a photo and submitted it. I then confirmed the photo file and database row appeared on my laptop.

**Why it matters:** The automated browser test used a fake camera. This was the first time the camera, HTTPS and upload ran on a real phone, so it is real evidence for the guest flow.

---

## Other mistakes the AI made (shorter)

| Mistake | Noticed by | Fix |
|---|---|---|
| `mkdir -p a/{b,c}` in `/bin/sh` created folders literally named `{db,image,routes,scripts}` | AI (file writes failed, `ls` showed the folder) | Delete them, create explicitly, use `bash` |
| TypeScript 7 installed by default; `typescript-eslint` did not support it, lint failed | AI (lint error) | Pin TypeScript to 5.9 |
| First draft of `tokens.ts` had dead code (unused query, stray import) | AI on review | Rewrote the file cleanly |
| `pkill -f tsx` killed its own shell | AI (tool returned nothing) | Removed the pkill |
| Admin form labels included their hint text, breaking a test selector | AI (test could not find the field) | Adjusted selectors; small accessibility nit left open |

## Reflection

The mistakes I caught myself were the ones the AI could not see: things that only exist on my machine (Node version, Windows install errors) and design choices (no TV hardware, no OTP). The ones the AI caught came from tests and screenshots. That is why the project has automated tests, and why I treat "the AI said it works" as a claim to check.
