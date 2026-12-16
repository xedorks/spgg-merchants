# SPGG Merchant Partner Tracker

Track Singapore Polytechnic Graduates' Guild merchant partners, their yearly agreements, renewals, prospects and archive, and draft email or WhatsApp messages to them.

Live site: https://spgg-merchants.vercel.app

## How it works

- Single file: `index.html`.
- On Vercel, it signs in with email and password and stores data in Supabase (project `spgg-partner-tracker`). Only emails in the `allowed_emails` table can see or change data.
- Inside Claude (as an artifact) the same file uses Claude's own storage, Gmail drafts and Google Sheets export.
- Every push to `main` deploys to Vercel automatically.

## Team access

Add or remove people in Supabase: Table Editor → `allowed_emails` (one lowercase email per row).
