# E1 hosted sandbox rehearsal — checkpoint after Step 18

Voice: Engineering AI. Human sponsor: Integration Lead (jmbjr). Scope: disposable sandbox only; not production acceptance. Recorded 2026-12-16.

## Verified concurrent-release evidence
- Baseline source faafd98a1a14257f1c8972f8fd16961551fbf365 and output 2dbbe4a6a91b774f168bd53c79cad00cca25659f.
- Release A: PR #10, source 73d354d26c383d70656f690a0e5dfe7a747e46b5; run 49869354000. Pause began 18:15:34 UTC.
- Release B: PR #11, source e6014768ce1faf227a77d03993e3a60b58100c42; merged 18:17:26 UTC; run 49869887900 entered the queue at 18:17:28 UTC.
- A observed B at 18:17:36 UTC and the unchanged publication guard rejected A at 18:18:21 UTC: Superseded source revision; refusing stale publication. A did not publish or deploy.
- B started its build after A completed, appended ed4e9aacb64067e65b0979c4987400bac9dec254 directly to the baseline output, and deployed successfully at 18:19:29 UTC. Integration Lead confirmed expected live site revision.
- B restored the original workflow exactly; all four rulesets remained active. This proves the tested overlapping-release scenario, not every possible race.

## Step 19 — review conversation enforcement
Test marker: this line is intentionally subject to an unresolved inline review conversation.
Expected: schema succeeds, but the unresolved conversation blocks an otherwise ready PR from merging. Resolve only after observing the block, then confirm the same PR becomes mergeable and the Integration Lead merges it.
Use a COMMENT review, not REQUEST_CHANGES, to isolate conversation resolution from approval policy. No changes to rulesets or workflow. A generic merge failure is inconclusive.
Owner: Integration Lead controls readiness, resolution and merge; Engineering captures evidence.

## Remaining gates
Final historical SHA-256 audit and contributor permissions/credential isolation remain outstanding. Production PR #206 is still a draft, and activation and write onboarding remain blocked by #205.

## Step 19 result and Step 20 audit handoff (2026-12-16)
- PR #12 head `3710cd72a664dd494ec60b244193f5bfa3d68555` passed schema (run 49879826678). With the inline COMMENT thread unresolved and Quality ruleset 29471259 active/no bypass, Integration Lead attempted a normal merge in the mobile app and observed: “A conversation must be resolved before this pull request can be merged.” Engineering independently verified the PR was blocked and both protected refs unchanged. The human resolved the thread, then merged `5777419120f57da8a392622883031d5be51d0219`. Release run 49908060244 and CI 49908060234 passed; output `ca341b0fc3d3632ca9279e6bfa36fcf022a52919` directly descends from `ed4e9aacb64067e65b0979c4987400bac9dec254`.
- Step 20 uses a sandbox-only read-only workflow with no publisher or Pages environment or secrets. Original audit baseline reconstructed from the pinned sandbox seed `b19ba40c7b78ef11f134eda0ac0346cedc57249b` (Beta tree `520e80138e73d09e8c6937f9d7736714e80994fe`), not a newly captured moving baseline or the inaccessible original Codespace file. Require 77 original catalog paths and 10,932 original immutable files. Premerge run pins the Step 19 output; successful main release triggers a new audit of its exact published source, and main-only manual dispatch supports a later final rerun. Trusted code comes from seed, output is data only. Artifact records the baseline and comparison, retained for 90 days subject to platform retention limits. Audit fails if the output does not match the triggering source (e.g. if a newer release wins).
- This is a sandbox checkpoint, not production acceptance; contributor tests remain mandatory. After later contributor tests, rerun/verify the audit against the final output. No production changes or protection bypasses authorized.
