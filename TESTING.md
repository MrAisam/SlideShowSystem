# Testing

Run the automated tests with `pnpm test`.

**Result: 44 tests passed.** Lint, type check and build also passed.

## What was tested

| What we checked | How | Result |
|---|---|---|
| A guest can upload a photo with a name and phone number | Automated test + real phone | Passed |
| The photo appears on the slideshow screen straight away with a "Just arrived" badge | Browser test | Passed |
| A returning guest (same phone number) gets their name filled in and is not asked for consent again | Automated test | Passed |
| A first-time guest must tick the consent box | Automated test | Passed |
| Phone number, name and photo are required and checked | Automated test | Passed |
| Files that are not images are rejected | Automated test | Passed |
| Photos are resized and location data (EXIF) is removed | Automated test | Passed |
| A guest can upload at most 3 photos per day | Automated test | Passed |
| Too many requests in a minute are blocked | Automated test | Passed |
| A wrong or old QR code link is refused | Automated test + browser test | Passed |
| Admin must log in, wrong password is refused | Automated test + browser test | Passed |
| Admin can hide a photo and it disappears from the screen; showing it brings it back | Automated test + browser test | Passed |
| Pause shows the welcome message instead of photos | Browser test | Passed |
| Erasing a guest removes their photos from the screen and the disk | Automated test + browser test | Passed |
| Real phone test: camera works over HTTPS, photo reaches the laptop | Done by hand | Passed |

## Not tested yet

- Uploading a HEIC photo from an iPhone gallery
- Two phones uploading at exactly the same time
- Running the slideshow on a real TV
