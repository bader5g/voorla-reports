# R2 CI pull-stage report — 2026-12-19

## Outcome

**BLOCKED BEFORE SWITCH.** The verified CI artifact was staged successfully, but the mandatory R2 browser gate passed only **23/28 checks**. Per `docs/ci-pull-stage.md`, all subsequent gates and the release switch were stopped. Live remains unchanged and healthy on `.next-rel-a`, BUILD_ID `tGSfQYCKUvZT5irt0UZCy`, commit `495858924`.

- Release: `build-20261219-c894355`
- Source commit: `c894355aeb8f60fe3a57f617e1d36d139626a9cb`
- CI run: #9, completed successfully on `master`
- Release target and current `origin/master`: both exactly `c894355aeb8f60fe3a57f617e1d36d139626a9cb`
- Staged slot: `.next-rel-b`
- Staged BUILD_ID: `M8lpJtDwWg2PUfepxOGcV`
- Artifact metadata: commit `c894355`, build time `2026-12-19T09:25:27.439Z`, finalized distDir `.next-rel-b`
- Preview: `http://127.0.0.1:3055`, healthy with database `ok` and commit `c894355`; stopped at `2026-12-19T13:30:06Z`
- Switch timestamp: **none — switch not attempted**
- Post-switch smoke: **not run because no switch occurred**

## Release assets and verification

| Asset | Published size | Downloaded size |
| --- | ---: | ---: |
| `voorla-build-build-20261219-c894355.tar.gz` | 29,478,929 bytes | 29,478,929 bytes |
| `voorla-build-build-20261219-c894355.tar.gz.sha256` | 109 bytes | 109 bytes |

Published SHA-256:

```text
d2de4711b0d6df46cfdd157500da32473d847f1bb07258a7d4122728cbe1dd98
```

Computed SHA-256:

```text
d2de4711b0d6df46cfdd157500da32473d847f1bb07258a7d4122728cbe1dd98
```

Byte-exact verification output:

```text
voorla-build-build-20261219-c894355.tar.gz: OK
```

The archive contained 3,951 entries. Every entry passed the absolute-path and `..` traversal check. Required paths `.next`, `public`, `package.json`, `package-lock.json`, `prisma`, `next.config.mjs`, and `scripts/release.sh` were present. The source tree was clean and matched the artifact for `package.json`, `package-lock.json`, `next.config.mjs`, `scripts/release.sh`, and the complete `prisma` directory. `npm ci` and `npx prisma generate` completed successfully. No Next.js build, TypeScript compilation, migration, or database write was performed.

All slot-contract markers and BUILD_ID assets passed before the atomic rename into `.next-rel-b`.

## Rollback state recorded before any switch

| Item | Recorded state |
| --- | --- |
| Current live slot | `.next-rel-a` |
| Current live BUILD_ID | `tGSfQYCKUvZT5irt0UZCy` |
| Current live commit | `49585892407b2991b5ca37692bb25647098ec808` |
| Free slot before import | `.next-rel-b` was absent on disk at verification time |
| Free slot after import | `.next-rel-b`, BUILD_ID `M8lpJtDwWg2PUfepxOGcV`; blocked candidate, not marked `ok` |
| Rollback target after aborted release | `.next-rel-a`, still live and bootable |
| Manual rollback archive | `/var/backups/voorla-next-rel-a-tGSfQYCKUvZT5irt0UZCy-20261218.tar.gz` |
| Manual archive size | 122,788,419 bytes |
| Manual archive SHA-256 | `9cf744360d24477f55c4427726ddb73cca252d2cd6eab1ca1804fce0d2e1eab5` |
| Fresh pre-import live archive | `/var/backups/voorla-next-rel-a-20261219-132421.tar.gz` |
| Fresh archive size | 19,204,766 bytes |
| Fresh archive SHA-256 | `ff4782d3c167bffab64e082f3b68a7a7cc4102f8bc2754bff2dbc275a8dbb7e5` |

The manual archive was checked again after the failed gate and retained its original size and checksum. Neither archive was deleted or overwritten. No old-target archive was created because `.next-rel-b` was absent.

## Gate summary

| Gate | Result | Detail |
| --- | --- | --- |
| Preview health | PASS | HTTP 200; application and database `ok`; commit `c894355` |
| Mobile payload budgets | PASS | **29/29**; all raw and gzip values within their documented budgets |
| Behavioral release gate | PASS | **5/5** |
| Nested geo + JSON-LD matrix | PASS | **20/20** |
| Nested mobile S9 browser matrix | PASS | **18/18**; maximum overflow 0 |
| R2 browser QA | **FAIL** | **23/28 passed, 5 failed** |
| R1 regression | NOT RUN | Mandatory stop after R2 failure; 0/33 executed |
| Hotel parity matrix | NOT RUN | Mandatory stop after R2 failure; 0/8 executed |
| Desktop pixel parity | NOT RUN | Mandatory stop after R2 failure; 0/4 executed |
| Flag-OFF desktop pixel parity | NOT RUN | Mandatory stop after R2 failure; 0/4 executed |
| Release switch | NOT RUN | R2 failure prohibits switch |
| Post-switch homepage + hotel smoke | NOT RUN | No switch occurred |

## Payload gate — 29/29 passed

Values are `actual / budget` in bytes. The three owner-approved ×1.01 budgets already present in `scripts/mobile-payload-budgets.json` were used; no budget was changed.

| Route | Raw | Gzip | Result |
| --- | ---: | ---: | --- |
| home | 954343 / 961934.1 | 264371 / 265000 | PASS |
| search | 1048011 / 1050000 | 289059 / 290000 | PASS |
| country | 1315562 / 1320000 | 356693 / 360000 | PASS |
| geo-index | 1338207 / 1340000 | 363806 / 365000 | PASS |
| city-and-short-hotel | 1543661 / 1552574.02 | 418361 / 420136.77 | PASS |
| hotel | 1462124 / 1470222.66 | 393457 / 394984.74 | PASS |
| landmark | 1330618 / 1335000 | 361739 / 365000 | PASS |
| landmark-short | 1330618 / 1335000 | 361739 / 365000 | PASS |
| checkout | 506701 / 520000 | 138742 / 142000 | PASS |
| booking | 442625 / 470000 | 125085 / 130000 | PASS |
| booking-print | 430572 / 480000 | 121174 / 135000 | PASS |
| account | 444854 / 480000 | 124583 / 135000 | PASS |
| account-bookings | 444917 / 480000 | 124604 / 135000 | PASS |
| account-booking-detail | 457281 / 500000 | 128119 / 140000 | PASS |
| account-booking-print | 447955 / 500000 | 125332 / 140000 | PASS |
| account-profile | 453515 / 480000 | 127331 / 135000 | PASS |
| account-security | 450293 / 480000 | 125981 / 135000 | PASS |
| account-support | 448365 / 480000 | 125895 / 135000 | PASS |
| account-privacy | 450293 / 480000 | 125982 / 135000 | PASS |
| account-export | 448361 / 480000 | 125486 / 135000 | PASS |
| account-recent | 457037 / 480000 | 128356 / 135000 | PASS |
| wishlist | 512837 / 520000 | 137971 / 142000 | PASS |
| compare | 475526 / 520000 | 135206 / 145000 | PASS |
| about | 429841 / 450000 | 121241 / 125000 | PASS |
| contact | 418415 / 450000 | 118668 / 125000 | PASS |
| faq | 414240 / 450000 | 117324 / 125000 | PASS |
| terms | 422304 / 450000 | 118486 / 125000 | PASS |
| privacy-policy | 422304 / 450000 | 118488 / 125000 | PASS |
| not-found | 335379 / 450000 | 99176 / 125000 | PASS |

## Behavioral release gate — 5/5 passed

| Check | Result | Evidence |
| --- | --- | --- |
| §22 browse-mode cleanliness | PASS | City and country had no browse price elements, price text, requests, or price-request payload references |
| Price batch honesty | PASS | HTTP 200; both requested slugs answered with honest priced/null outcomes and boolean `transient` flags |
| Single hotel FAQPage JSON-LD | PASS | Exactly one matching FAQPage confirmed by the geo/JSON-LD matrix |
| 375px horizontal overflow | PASS | Home and city had zero overflow in all exercised states; nested mobile matrix 18/18 |
| Staged health | PASS | HTTP 200; database `ok`; staged commit `c894355` |

## R2 browser gate — 23/28 passed, 5 failed

The dated response contained six room cards with two radio plans each. The cheapest plan was preselected at both 375px and 320px. Each card had one collapsed summary but **zero `.rbook-main` CTAs**, so the required single «اختر هذه الغرفة» booking CTA gate failed. The no-JavaScript crawler found 12 SSR plans and zero CTAs. Checkout navigation, selected-plan payload, quantity arithmetic, and real-checkout amount checks could not execute because the CTA selector was absent.

| # | Check | Result |
| ---: | --- | --- |
| 1 | `MobileHotel.tsx` payment purge | PASS |
| 2 | `CheckoutClient.tsx` payment purge | PASS |
| 3 | 375 browse HTTP and §22 UI | PASS — plans 0, summaries 0, badges 0, gate prices 0, price text false |
| 4 | 375 browse §22 requests | PASS — 0 requests |
| 5 | 375 browse zero overflow | PASS — 0px |
| 6 | 375 browse zero JS errors | PASS — 0 errors |
| 7 | 375 radio plan semantics | PASS — 6 cards, 2 plans each, radio attributes present |
| 8 | 375 cheapest plan selected by default | PASS |
| 9 | 375 collapsed summary and one CTA per room | **FAIL — summaries 1 and CTAs 0 per card** |
| 10 | 375 board labels come from board codes | PASS — live rows exposed empty board codes |
| 11 | 375 benefits exactly match rate fields | PASS |
| 12 | 375 pay-at-hotel UI purged | PASS |
| 13 | 375 dated zero overflow | PASS — 0px |
| 14 | Summary expands rate rows | PASS |
| 15 | Click moves radio selection | **FAIL** |
| 16 | Selected radio has filled visual state | PASS |
| 17 | Space moves radio selection | PASS |
| 18 | Enter moves radio selection | PASS |
| 19 | 375 dated interaction | **FAIL — selector `#roomsSource [data-mobile-room] .rbook-main` not found** |
| 20 | 320 radio plan semantics | PASS — 6 cards, 2 plans each, radio attributes present |
| 21 | 320 cheapest plan selected by default | PASS |
| 22 | 320 collapsed summary and one CTA per room | **FAIL — summaries 1 and CTAs 0 per card** |
| 23 | 320 board labels come from board codes | PASS — live rows exposed empty board codes |
| 24 | 320 benefits exactly match rate fields | PASS |
| 25 | 320 pay-at-hotel UI purged | PASS |
| 26 | 320 dated zero overflow | PASS — 0px |
| 27 | 320 dated zero JS errors | PASS — 0 errors |
| 28 | Crawler SSR radio plans without duplication | **FAIL — plans 12, CTAs 0, sheet plans 0, sheet hidden true** |

Evidence files on the server:

- `logs/mobile-payload-gate.json`
- `logs/release-qa-mobile-geo.json`
- `logs/release-qa-mobile-s9.json`
- `logs/hotel-rooms-pattern-r2.json`

## Live preservation and anomalies

- No release switch or PM2 restart occurred. `.next-release/current` remains `.next-rel-a`; the staged pointer remains empty and release status remains the pre-existing `failed killed` value. The blocked artifact was not marked `ok`.
- Final live health after preview shutdown: HTTP 200, application `ok`, database `ok`, commit `495858924`, build time `2026-12-17T23:54:42.356Z`.
- The application source working tree remained clean. No application code or release script was changed.
- The initial context described an incomplete `.next-rel-b`, but the directory was absent when inspected. It was therefore created from the verified CI artifact without an old-slot rename.
- The procedure's untracked scratch directory initially tripped its own clean-tree check. The scratch directory was moved intact to `/tmp/voorla-ci-import.RqNXOc`; no source was changed or ignored.
- `npm ci` warned that the shell's Node `v22.23.4` does not match the package's declared Node `20.x`; the staged preview used the live interpreter selected by `release.sh` (`/usr/bin`). npm also reported 17 dependency audit findings (5 moderate, 10 high, 2 critical). No dependency or audit-fix changes were made.
- No step exceeded the 10-minute hang limit.

Report URL: https://raw.githubusercontent.com/bader5g/voorla-reports/master/reports/r2-pull-stage-2026-12-19.md
