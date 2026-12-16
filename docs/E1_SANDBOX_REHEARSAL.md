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
