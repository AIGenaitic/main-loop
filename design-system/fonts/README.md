# Fonts

Main Loop uses two typefaces. Both are **free for commercial use**.

## Satoshi (primary, display)

- **License**: Free commercial use via Fontshare
- **Download**: https://fontshare.com/fonts/satoshi
- **Steps**:
  1. Open https://fontshare.com/fonts/satoshi
  2. Click "Download Family" (top-right)
  3. Unzip the downloaded archive
  4. Copy these files to `design-system/fonts/`:
     - `Satoshi-Light.otf`
     - `Satoshi-Regular.otf`
     - `Satoshi-Bold.otf`
     - `Satoshi-Black.otf`
  5. Italics not needed (we don't use them)

## Inter (secondary, UI)

- **License**: SIL Open Font License (free, open source)
- **Download**: https://fonts.google.com/specimen/Inter
- **Steps**:
  1. Open https://fonts.google.com/specimen/Inter
  2. Select Light 300, Regular 400, Bold 700
  3. Click "Download family"
  4. Unzip, copy these files here:
     - `Inter-Light.otf` (or `.ttf`)
     - `Inter-Regular.otf`
     - `Inter-Bold.otf`

Alternatively, Inter is loaded directly from Google Fonts in Next.js via `next/font/google` — no local files needed. Save the bandwidth.

## After downloading

The fonts are loaded by the Next.js app via `next/font/local` (Satoshi) and `next/font/google` (Inter). See `design-system/TYPOGRAPHY.md` for the exact code.

## Web font for Creatomate (video subtitles)

Creatomate uses Google Fonts directly for video rendering. Inter Bold is available there. No upload needed for video subtitles.

For Satoshi inside videos (if ever needed), upload the OTF files to Pantheria's font library or pass the URL via API.

## Licensing reminder

Both fonts are free for commercial use. Always include attribution in the project:

- README: "Typography: Satoshi by Indian Type Foundry (Fontshare) + Inter by Rasmus Andersson (OFL)."
- About page: same line in the credits section.

## Cost so far

**$0**. Both typefaces are free.
