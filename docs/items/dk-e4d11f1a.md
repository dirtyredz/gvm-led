---
id: dk-e4d11f1a
type: feature
created: 2026-10-28
status: verify
since: 2026-12-27
area: android
priority: P1
rank: yt
parent:
fixes: []
blocked_by: [dk-368560e7]
relates: []
---
# Android step 2B: verified APK download and installer hand-off


Slice 2B of docs/plans/android-app.md Amendment A. Download and install: stream the signed APK to a private .part file under the contract ceiling, verify size and SHA-256 against the validated manifest, inspect package/version/minSdk/signer against the bundled pin and the installed identity, then hand a FileProvider content URI to the Android installer. REQUEST_INSTALL_PACKAGES with the unknown-sources settings excursion; Open release page fallback; cancellation and restart clean incomplete files; success only from the installed version read back.

Acceptance (owner, on the phone): installing a higher signed release over the existing one keeps data (names, later groups); first-use permission, denial and installer cancellation recover; record actual taps (target: Check, Download and install, Install).

## Notes

### 2026-12-22T07:09:23.554Z · open · agent

Sweep 2026-12-22: built and released (android-v0.1.7). Owner step left: update in-app from an older signed release to a higher one and confirm names/groups survive, and that permission denial and installer cancel recover.
