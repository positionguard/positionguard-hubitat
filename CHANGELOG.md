# Changelog

HPM reads the version and release notes from `packageManifest.json`; this
file is the history for people reading the repo.

## 1.6.0 — unreleased

- New "Position age limit" setting under *Moving areas*: 2, 5 or 15
  minutes, default 2. The app sends it on every move as
  `POST /areas/{id}/move?max_position_age_seconds=` (120, 300 or 900).
  PositionGuard accepts 1-900 and refuses anything else with a 400, so
  an unset setting (a hub updated from 1.5.x) or any unexpected value
  sends 120. Still no request body.
- Needs PositionGuard with the caller-chosen limit (backend `05bee1f`,
  29 Sep 2026). A PositionGuard without it ignores the parameter and
  applies its own two minutes.
- `position_too_old` now reads "Your last position is N minutes old and
  the limit is M minutes, so the area wasn't moved." That is
  PositionGuard's wording, shown verbatim, so 1.5.x hubs got it too.
- Only the app changed. Driver header lines move to 1.6.0 to stay in
  step with the manifest.
- Harness: `hub_harness.groovy` TM2 (the parameter when unset), TM5 (new
  wording), TM13 (300/900/120 and the fallback for unexpected values).

## 1.5.1 — 2026-09-29

- Update the app and both drivers together. A hub with the 1.5.x app and
  an area driver from before 1.5.0 has no `lastMoveResult` or
  `lastMoveAt` attributes; `deliverMoveResult` catches the
  `MissingMethodException` and only writes a log line. The manifest
  release notes say this too, since HPM shows those and not this file.
- Area devices of a group that is no longer active (deselected, or gone
  from `GET /groups`) are marked unavailable after every successful
  `/groups`, through the driver's existing `markUnavailable()`. They were
  never reconciled before and kept `countAvailable` `true` with a frozen
  count. They are not deleted: a deleted device leaves the rules that use
  it "Broken". Re-selecting the group restores them on its next
  area-counts response. A failed `/groups` marks nothing.
- Pushing such a device's button now says to select the group again
  under *Apps → PositionGuard → Groups* or remove the device, instead of
  "isn't linked to a selected group any more".
- `lastMoveResult` starts as "No move yet" and `lastMoveAt` as "never",
  set in `installed()`, `updated()` and on the next count update, and
  only where the attribute has no value yet.
- Hub-side messages say "the PositionGuard app on your hub (Apps →
  PositionGuard)" and phone-side ones "the PositionGuard app on your
  phone".
- Harness: `hub_harness.groovy` TA6 (inactive group's devices marked,
  never deleted; failed `/groups` marks nothing; the push message);
  `area_driver_harness.groovy` AD5 (starting values, never overwriting a
  real one).

## 1.5.0 — unreleased

- Area devices get a "move here" button. The PositionGuard Area driver
  now declares `Momentary` and `PushableButton` (with `Actuator`); one
  `push(buttonNumber = 1)` serves both `push()` and `push(1)`. Pushing it
  asks the app to call `POST /areas/{id}/move` with no request body, which
  moves the area to the position PositionGuard already holds for the key's
  owner.
- Opt-in twice. The app preference "Allow this hub to move areas" (off by
  default) is checked before any request. The key must also have been
  created with `areas:move`; the hub can't ask the API for a key's scopes,
  so it learns this from the `MISSING_SCOPE` reply and shows that reply
  as-is.
- Two new attributes on area devices: `lastMoveResult` (a sentence: the
  outcome, or the API's `error` message unchanged) and `lastMoveAt`
  (ISO-8601 UTC, set only when the centre actually changed). A move reads
  "Hotel moved 341 km (212 mi) to your phone's location"; under 1 km it
  uses metres and feet.
- The move path has its own response handling and never calls
  `handleAuthFailure`, for any status, 401 included. A refused or failed
  move can't stop polling or touch presence devices.
- Every area device gets the button, including areas the key's owner
  didn't create (PositionGuard's 403 is shown) and both devices of an
  area linked to two groups (either one moves the same area).
- No coordinates anywhere: the request has no body, and the response
  carries a distance and an age.
- `numberOfButtons` is set to 1 on install, on save, and on the first
  count update, so devices created before 1.5.0 pick it up without being
  re-created.
- Harness: `tests/hub_harness.groovy` gains 13 move scenarios (preference
  off, request shape, moved, moved:false, the six refusals, 403 not-owner,
  403 `MISSING_SCOPE`, 401, 404, 429, timeout, no coordinates), with the
  polling-intact check after each 403/401. New
  `tests/area_driver_harness.groovy` covers the driver's button and result
  events.

## 1.4.1 — unreleased

- `positionFresh` follows the server's `position_fresh` when the server
  sends it. During an area hold (a quiet phone last confirmed at one of
  the member's saved places) `safetyStatus` stays `at_area`, as the server
  says, and `positionFresh` now reads `false` — it read `true` before.
  Servers that don't send the field get the previous behaviour.
- Entering a hold, the descriptionText reads "<name> was last confirmed
  at a saved place <age> ago", with the age in minutes under 90 min
  ("45 min ago") and in hours after, to one decimal when not whole
  ("10 h ago", "2.5 h ago").
- No new attributes or capabilities. `presence` and `currentArea` are
  unchanged.
- The app, member driver and area driver header lines now carry the
  package version (they had stayed at 1.3.1 through 1.4.0).
- `tests/driver_harness.groovy`: an off-hub harness for the member
  driver's safety and freshness rendering.

## 1.4.0 — 2026-09-02

See the release notes in `packageManifest.json`.
