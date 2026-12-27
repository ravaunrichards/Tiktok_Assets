# TikTok Reference Assets and Research

**Repository:** `ravaunrichards/Tiktok_Assets`  
**Status:** Reference-only research and metadata repository  
**Imported:** 2026-12-27

This repository is the canonical home for TikTok-related public product research, reference-gift metadata, external media links and the TIKORA reference crosswalk that were previously stored inside the main TIKORA repository.

It is **not** an official TikTok repository and does not contain TikTok's proprietary source code or a production-ready TIKORA asset bundle.

## Contents

| Path | Purpose |
|---|---|
| `docs/TIKTOK_FEATURE_SURFACE_MAP.md` | Public product-surface research mapped to independently authored TIKORA asset families |
| `docs/TIKTOK_RESEARCH_AND_REFERENCE_BOUNDARIES.md` | Research sources, rights boundaries and limitations |
| `catalog/REFERENCE_GIFT_INDEX.json` | Consolidated 1,687-entry reference-gift catalogue, including provider-hosted image and detail-page URLs |
| `catalog/REFERENCE_TWIN_MAP.json` | Five-item crosswalk from visual reference examples to separately authored TIKORA-original concepts |
| `MIGRATION_MANIFEST.json` | Source paths, original Git blob SHAs, migration scope and integrity checks |

## Important distinction: references vs production assets

- Gift names, coin values, third-party catalogue fields and image URLs are retained as **reference metadata only**.
- Image URLs point to their existing providers. This repository does not download, mirror, rehost or redistribute those images.
- No TikTok MP4s, animations, audio, logos, screenshots or other binary media were copied into this repository.
- The five MP4 example records preserve the repository and path values recorded in the source crosswalk (`ravaunrichards/Temporary-animations-gifts-references-live-gifts`). GitHub returned 404 when that repository was checked through the current connection, so the files' present availability and permissions could not be verified in this migration; no media files were copied.
- TikTok names, artwork, animation expression, sounds, marks and UI must not be treated as TIKORA production deliverables. Create independent TIKORA naming, artwork, motion and audio, and obtain documented rights where applicable.

## TIKORA integration contract

The application remains in [`ravaunrichards/Tikora`](https://github.com/ravaunrichards/Tikora).

The following are deliberately **not** moved:
- `src/gift-catalog.ts`: the app's local compatibility adapter, retained for its existing synchronous imports, build and catalogue validation.
- Supabase gift-catalogue migrations and active catalogue tables.
- Wallet, coin spending, `send_gift` RPC, ledger, payment configuration, gift idempotency and realtime LIVE event processing.
- TIKORA-original asset catalogue and its production workflow.

This keeps the current app and LIVE gift paths working without introducing a browser-time dependency on GitHub or a second asset database. The migrated index is the canonical research/reference inventory; the app adapter remains an intentional runtime projection until a separately tested integration change is made.

## Verification

The migration matched all **1,687 of 1,687** source reference IDs to the current app catalogue, with zero duplicate IDs and zero coin-value mismatches. See `MIGRATION_MANIFEST.json` for source blob SHAs and details.

## Usage

Treat this repository as an internal research input. Verify provider URLs, current regional availability, prices and permissions before any product or commercial decision. Production TIKORA experiences must use independently authored and rights-cleared TIKORA assets.
