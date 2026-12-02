# 📦 ImportShield: import tracking & feasibility app

[← Back to profile](../README.md)

> 🔒 Source code is private.

**A mobile app for personal importers in Israel, built around two questions.**

| Before you buy | After you buy |
|---|---|
| **May I import this?** Which approvals does it need? **What will it really cost** to my door, including tax, VAT and broker fees, per shipping channel? | **Where is it? Is it late?** And when something goes wrong, **what evidence do I have** to file a claim? |

## Before you buy: the feasibility engine

- Search a product in Hebrew or English and get a clear answer: allowed, needs approval, or not allowed for personal import.
- **Full landed cost**: official tax rates, VAT thresholds, and the carriers' published broker fees, compared side by side across postal and courier channels.
- Built on official sources: the government's personal-import product catalogue and the Tax Authority's rate table, plus a browsable category tree.
- The answer always ends inside the app, with no "go check another website".

## After you buy: tracking with evidence

- Add a package by tracking number or by sharing it from any app.
- **Automatic sync** in the background every hour, even when the app is closed.
- **Push notifications**: arrived in the country, customs, ready for pickup, delivered, pickup reminder, and an alert when you may be entitled to compensation.
- **A live health score** per package, computed at read time so a late package shows as late even when nothing new has arrived.
- **Tamper-proof evidence log.** Every event is kept with two timestamps (when it happened and when we learned of it), append-only, never deleted.
- **Claim letter generator.** It names the legal ground first, then writes the letter from the evidence log.
- Documents and invoices are kept in private storage.

## Engineering highlights

- **Security in the database, not only in the app.** Row-level security on every table, verified by database tests. Even guest mode limits are enforced on the server.
- **Spec-driven.** A bilingual PRD where every product decision is dated and explained.
- **Heavily tested.** 500+ app tests, ~190 database tests, and tests for the server functions.
- **Three languages** (Hebrew, English, Russian) with full RTL, and dark and light themes.

## Status

Tracking, sync, notifications and the feasibility engine work end to end on a real device with real parcels. Next: the PDF evidence report and monetization.

**Stack:** Flutter · Dart · Riverpod · Supabase (PostgreSQL, Auth, Storage, Edge Functions, scheduled jobs) · easy_localization
