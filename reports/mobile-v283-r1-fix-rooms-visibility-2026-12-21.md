# Mobile v283 Round 1 follow-up — Rooms visibility behind the gate

## Outcome

Published the scoped follow-up that removes in-page room-type cards from the mobile hotel page flow while preserving them in the SSR DOM and showing them only inside the rooms sheet.

- Final commit: `00adb48a8f4b187a852ee854da2d500646e20d7c`
- Base commit: `2ea02224ae573c7db1aa76a1fef43c4a95ad8992`
- Live slot: `.next-rel-a`
- BUILD_ID: `El4pmxzwDd0n_l54twJJI`
- Rollback slot: `.next-rel-b`
- Rollback BUILD_ID: `NIeNsNzs1S1sa9yLzxh_R`

## Implementation

- Added the HTML `hidden` attribute to `#roomsSource`, giving it computed `display:none` and zero page-flow height without removing its SSR children.
- Moved the existing dated toolbar outside `#roomsSource`; the gate, «اختر الغرف» CTA, filter chips, and «المتاح لتواريخك: X من Y» counter remain visible.
- Left the existing rooms-sheet move/return mechanism unchanged. Opening the sheet still moves the source children into `#roomsSheetBody`; closing returns them to the hidden source.
- Preserved browse and dated rates behavior, unavailable room-type DOM and actions, room information sheets, filters, and booking controls.
- Removed one redundant gallery-slide radius declaration to keep the initial hotel payload inside its existing budget. The gallery parent retains the visible radius and clipping.
- Desktop and flag-OFF paths were not edited.

## Files changed

- `app/[lang]/mobile/hotel/MobileHotel.tsx`
- `app/[lang]/mobile/hotel/mobile-hotel.module.css`
- `scripts/mobile-v283-r1-qa.mjs`
- `test/unit/mobile-hotel.test.mjs`

## QA evidence

The permanent `scripts/mobile-v283-r1-qa.mjs` gate now includes the rooms-visibility contract.

- Previous live/rollback build at `2ea02224a`: **37/43 passed, 6 failed**, recorded in `logs/mobile-v283-r1-visibility-old-final.json`. All six failures are the new hidden-source and close-return assertions in browse and dated modes.
- Final staged build: **43/43 passed**, recorded in `logs/mobile-v283-r1-visibility-final.json`.
- Final live build: **43/43 passed**, recorded in `logs/mobile-v283-r1-visibility-live.json`.
- Mobile unit suites: **665 passed, 0 failed**.
- TypeScript and `git diff --check` passed.
- Payload gate: **29/29 routes passed**; hotel gzip was `394978`, below the `394984.74` budget.
- Standard release behavioral gate: **5/5 passed**.
- Mobile geo/JSON-LD matrix: **20/20 passed**.
- Mobile browser matrix: **18/18 passed**, with zero measured overflow.

The browser gate proves that `#roomsSource` is hidden with its cards retained in browse and dated modes; the toolbar remains visible; opening the gate reveals all cards in the sheet; closing returns every card to the hidden source; unavailable states and rate-plan behavior remain intact; and there are zero console errors, zero 375px overflow, and zero pre-date rate requests. Existing real wheel/CDP touch scroll-lock, room information, fullscreen gallery, and wholly unavailable checks remain green.

## Release verification

The successful build used `RELEASE_COLD=1` with `NODE_OPTIONS=--max-old-space-size=3072`; the release memory guard remained active. `release.sh` finished with status `ok`, and the single switch moved `.next-rel-b` → `.next-rel-a` with exactly one `voorla` restart.

- Local and public `/api/health` return HTTP 200, database `ok`, and commit `00adb48a8`.
- `https://voorla.com/ar/hotels/kuwait/al-asimah/kuwait-city/city-tower-hotel-3` returns 200.
- `https://voorla.com/ar/hotels/kuwait/kuwait-city` returns 308 to the canonical city URL.
- The complete 43-check browser gate passed against the live process after the switch.

Report URL: https://raw.githubusercontent.com/bader5g/voorla-reports/master/reports/mobile-v283-r1-fix-rooms-visibility-2026-12-21.md
