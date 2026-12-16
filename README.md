# SPGG Merchant Partner Tracker

Track Singapore Polytechnic Graduates' Guild merchant partners, their yearly agreements, renewals, prospects and archive, and draft email or WhatsApp messages to them.

Live site: https://spgg-merchants.vercel.app

## How it works

- Single file: `index.html`.
- On Vercel it stores data in Supabase (project `spgg-partner-tracker`).
- Sign-in is currently OFF (`SB_OPEN=true` in `index.html`, plus open policies for the `anon` role in Supabase): anyone with the link can view and edit. The site is hidden from search engines. To require team sign-in again, set `SB_OPEN=false` and drop the "Open …" policies (see the `open_access_no_login` migration).
- Inside Claude (as an artifact) the same file uses Claude's own storage, Gmail drafts and Google Sheets export.
- Every push to `main` deploys to Vercel automatically.

## Team access

Add or remove people in Supabase: Table Editor → `allowed_emails` (one lowercase email per row).
