# Research Journal 42 · Exact-version integrity review

BTLB-RJ42-PRIMARY-VERIFY-1 / BTLB-RJ42-REVIEW-ACK-1 · November 29, 2026

**Review COMPLETE. Scientific and technical assessment PASS within the verified Category 5 engineering and documentary software scope.** The original provisional assessment and publication provenance finding led to the primary-record and supplemental reviews. Completion retains the package findings below.

## Exact edition

- Full Blogger ID: tag:blogger.com,1999:blog-5793283855177519383.post-5661460533494917047
- Published 2026-11-28T13:48:34.204-06:00, updated 2026-11-28T13:48:34.205-06:00
- Article: https://www.beyond-the-light-barrier.com/2026/11/research-journal-42-before-testing-the-fix-measure-the-baseline.html
- Decoded live Blogger HTML and snapshot HTML SHA-256: 1ec2be246493a53966acfd40839b4e4113affffd199ae3bd6461bed6719fbced
- Snapshot: articles/5661460533494917047/1ec2be246493a53966acfd40839b4e4113affffd199ae3bd6461bed6719fbced.json, commit d103661e15020f3c7fb7bcdb137717be34945c4a, Git blob 28be491d92d8fd29d1078225af730edce3251562
- Raw snapshot SHA-256: 05d027d971bf85c8f780692f4302b25759d9d8e3fbbfad6c0324dd981083d17a
- Extracted text SHA-256: f7eebc40ae8dfa225138f9b5e04767eb04285dbd279300434565fda5e934e40b
- Fresh manifest at 5be0e9aaeace0640515582842e5a82e5642e73e7, blob 4c1a0a321fb185348548eb154da1f6a8e2839f86, reported one pending edition and a successful check at 2026-11-29T13:33:07.251Z.

## Primary evidence

The September 25 inventory contained 21 matching files and the September 26 inventory contained 24. The three additions were Research Method v1.1 and Cross-Platform Execution Environment v1.0 and v1.1. The conversational count of 26 remains uncorroborated. The raw baseline covers 683 files. The first preservation checker produced false collisions through nullable IDs. Matching by unique raw evidence path corrected the checker, and both attempts remain in the record. The first native Windows attempt passed WC archive checks but VAPE failed with ModuleNotFoundError. The corrected attempt verified the snapshot import location and both checks passed. Archive checks also covered native macOS ARM64 and supplemental emulated Linux s390x. These are documentary archive and software checks.

Discovery Summary v5 retains 20 PASS, 8 FAIL and 2 INCONCLUSIVE. The continuation and Windows records are pinned at 2b6c1c7819b6c8d026bf471c2c491da0f626606c and 455112540aaeaccbc5859327678af4efc876f688 under docs/architecture/AR-1.7/continuation-20260926/. The bounded review, admission and observations are pinned at d4d01c463d81efbd020369dd100fc743fc099aed, ead7c3aae7e8f2ab45259c506bcdcef08f1bdea7 and 747ef548f2ce12a004fe3adaa0c14cdcaa4a0703 under docs/architecture/AR-1.7/review-admission-20260926/. The baseline was 51e6d4cfe1e5b906b0691df006205160a4184f5d. The manifest checks matched 151/151 continuation, 2/2 Windows and 12/12 increment entries.

### Historical baseline fixtures

All rows matched their predeclared expectations exactly on native macOS ARM64 with Python 3.12.14. The time inputs were a controlled clock with a 100 ms limit. Work used a 100-unit cap. Restart, scheduling, persistence, artifact-payload boundaries and performance are outside the coverage.

| Fixture | Input | Expected and observed | Historical result |
|---|---|---|---|
| S6-BASE-DEADLINE-99 | 99 ms | OK, used 0 | PASS |
| S6-BASE-DEADLINE-100 | 100 ms | TimeoutError, used 0 | PASS |
| S6-BASE-DEADLINE-101 | 101 ms | TimeoutError, used 0 | PASS |
| S6-BASE-WORK-0-99 | 0 + 99 | OK, used 99 | PASS |
| S6-BASE-WORK-0-100 | 0 + 100 | OK, used 100 | PASS |
| S6-BASE-WORK-0-101 | 0 + 101 | ResourceExhausted, used 0 | PASS |
| S6-BASE-WORK-95-99 | 95 + 4 | OK, used 99 | PASS |
| S6-BASE-WORK-95-100 | 95 + 5 | OK, used 100 | PASS |
| S6-BASE-WORK-95-101 | 95 + 6 | ResourceExhausted, used 95 | PASS |
| S6-BASE-MEMORY-NONE | Healthy control | SUCCESS, 1 output, 1 port, no diagnostics, 1 execute, 2 verifies | PASS |
| S6-BASE-MEMORY-EXECUTE | Inject MemoryError in execute | RESOURCE_EXHAUSTED and INTERNAL_ERROR, 0 outputs and ports, 1 execute, 1 verify | PASS |
| S6-BASE-MEMORY-VERIFY | Inject MemoryError in declaration verification | INVALID_INPUT and INVALID_SCHEMA, 0 outputs and ports, 0 executes, 1 verify | PASS |

The memory fixtures establish exception routing. The frozen contract defines no numerical memory quota. The combined corrective release remains **NOT READY** and all 98 corrective scenarios remain **BLOCKED_ADMISSION / NOT_RUN**. Independent executable and scientific reproduction are unestablished.

## Publication and evidence package

November 28, 2026: the owner approved manuscript v0.2 and the previously verified six-file evidence package in Research Paper Development – Part 2. Final Blogger publication was pending in that decision. November 29, 2026 (America/Chicago): the owner explicitly authorized continued public availability of post 5661460533494917047 at the exact decoded HTML digest above and confirmed the six digests below. The decision is effective on November 29 and preserves the date and scope of the earlier approvals and publication event. Successor package bytes require separate version identity, checksums and applicable authorization.

| Member | SHA-256 |
|---|---|
| BASELINE-FIXTURES.json | 6ad889b5d363953d27b7dcca10a32d0b48349cfe65a24e8d80750dd78178445a |
| EXCERPTS.md | 7d31634621c3795fbcf4400e22689e041f05fedcc95ddaa137af04ffd89d9931 |
| MANIFEST.json | bea2354ab8d0602cd26e37abfc1b03080c5ff1ef3ad8ca0f8feb3d2d2d354a2d |
| README.md | 4f20e482635902f901160d6baaf36d0156c54e6fd3446f96a7a19ad76dbd639b |
| SHA256SUMS | e1db68bd1b69ec41cd4a7e6a6b771876aedafa8b35edbcdf0972dcba536ef9c8 |
| TRACEABILITY.json | b3ff328e4f4f5f19f0391bfaf3c84e5786aa8a3af731d8b236c6f5480f9a3f53 |

The retained November 28 anonymous ZIP rehashed at the member level. On November 29, Incognito verified signed-out folder access and the six listed names. A fresh download attempt yielded no ZIP, so current anonymous download bytes remain unverified. README.md retains candidate and pending-approval/access wording. MANIFEST.json retains the local-candidate status. These remain a publication metadata finding. The article's conceptual figure identifies its source, illustrative scope and alternative text.

## Archival disposition

RJ39, RJ40, RJ41 and RJ42 each retain their historical archival HOLD and have a verified November 28 successor **documentary archival PASS**. The deposit is 0e7021b5c8d7772490db9c9835f5dd9024762b47, registration is 0010f7834bdff5fa4eaf4ea3c7ce71b09d13cd33, and owner closeout is bb34f411354ed2a8232abd8015c66511ecf1cce3. Verification covered the deposit, registrations and closeout. Scientific and software dispositions are separate from this documentary closeout.
