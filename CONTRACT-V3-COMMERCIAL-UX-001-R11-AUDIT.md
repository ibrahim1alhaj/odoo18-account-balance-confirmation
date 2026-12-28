# R11 full-contract audit — R10 to R11 draft

Baseline: `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` — Owner-signed R10
Baseline delivered-file SHA-256: `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05`
Draft audited: `CONTRACT-V3-COMMERCIAL-UX-001-R11-DRAFT.md`
Draft delivered-file SHA-256: `13bd908e8de30a1060aa0ac8c342c9579fbee361bd05b3e302aedcb7edfc9164`
Draft canonical SHA-256: `9ee47eeb2ae5b5c1f9c4cbda525eb604152f455582419d8b9e0553c3fb61a684`

## Scope and evidence

The audit covered Sections 0 through 14 and Annex A, including all file/artefact requirements, acceptance criteria, test matrices, gate conditions, visual specifications, and historical revision records. The raw SG-0 archive `SG0_COMPLETE_EVIDENCE_R7.zip` has SHA-256 `cb4819d084bc53064d7ca14ada67396ec2cb89e478f70578434e006487bc891f`. Its `r6_Security_61.log` has SHA-256 `f33605e060ac5d8b9b761ddf99d7ae439bba06c05dca05d2d804bfc74c637dfe` and contains 40 unique class/method tests in five classes, with 0 failed, 0 error(s), and zero SKIP events. No test or service was executed in the sandbox; this was a static contract and raw-archive audit.

## Findings and dispositions

| Contract area | Finding | R11 draft disposition |
|---|---|---|
| Header metadata | R5/R6 were still named as issued/final authorized revisions and the draft date was stale. | Formal metadata now records R10 as current authorized revision and R11 as a draft; no draft date was invented. |
| Section 0 revision/status | R10 was the current signed revision. | R11 is marked draft pending issuance and Owner signature; R10 remains sole authorized revision. Added `Current status precedence` so historical gate/authorization records do not open or close current gates. |
| Sections 0.7–0.9 | Historical R4/R5/R6/R7 text contains 61/401 references and SG-0-only statuses. | Preserved verbatim as history. New Section 9.1.6 expressly supersedes those references for current gates; no historical text was rewritten. |
| Section 2.2 UX-2 | Visual requirements were not sufficiently measurable for the requested commercial PDF/portal presentation. | Added Section 2.2.9 with measurable PDF, portal, and live-evidence requirements; no new acceptance criterion ID or data/model/controller change. |
| Section 5.11 | Report specification did not include the new logo/contact/grid details. | Aligned with Section 2.2.9 while preserving A4, repeated header/footer, block order, result banner, and no-orphan rule. |
| V3-AC-06 | Direction/template criterion did not cover the new page frame. | Added the Section 2.2.9 page-frame requirement and mapped visual verification to existing V3-T-PDF-07. |
| V3-AC-07 | Separation criterion was not explicit about framed blocks/grid. | Added framed blocks and Section 2.2.9 grid reference; V3-T-PDF-03 unchanged. |
| V3-AC-08 | Result criterion used the 401 set and lacked the requested checkbox measurement. | Added the two labelled text/visual checkboxes and replaced the 401 reference with the prior regression reporting set; V3-T-PDF-04 unchanged. |
| V3-AC-09 | Signature/stamp criterion lacked the fixed-height grid reference. | Added Section 2.2.9 fixed-height grid; V3-T-PDF-05 unchanged. |
| V3-AC-11 | Portal criterion lacked visual hierarchy/badges. | Added Section 2.2.9 hierarchy and readable badges without changing the data contract; V3-T-PTL-01 unchanged. |
| V3-AC-13 | Required 61 Security tests and the 401 set. | Corrected to 40 Security tests and the Security group of the prior regression reporting set. |
| V3-AC-14 | Listed 360/768/1440 but not the contract's 1024 breakpoint. | Aligned to 360, 768, 1024, and 1440 pixels; retained 44x44 targets and bilingual readability. |
| V3-AC-28 | Required the 401 prior tests/set. | Replaced with the prior regression reporting groups/set; raw output and 0/0/0 requirements remain. |
| Section 8.2 | Thirty-six criteria across eight groups. | Unchanged; no criterion ID was added, removed, or renumbered. |
| Section 9.1 | Security 61 and Total 401 conflicted with R7's corrected overlapping matrix. | Security changed to 40; Total is N/A with no independent-test sum; the five groups are named the prior regression reporting set. |
| Sections 9.1.2 and 9.1.4 | Used 401 tests and Security 61. | Now use the five prior regression reporting groups and Security 40. |
| Section 9.1.6 | No single current rule distinguished historical references from operative gates. | Added express historical-reference precedence and the R7 overlap/no-double-count rule. |
| Section 10.3 SG-0 | Used a live 401 test run. | Uses the prior regression reporting set with all five groups rerun. |
| Section 10.3 SG-3 | Entry said R9 effective authorization; exit used the 401 set and lacked the new visual reference. | Entry now requires R11 effective authorization; exit requires Section 2.2.9 conformance and the prior regression reporting set. |
| Section 10.3 SG-4 | Used the 401 set. | Uses the prior regression reporting set; UX-3 scope is unchanged. |
| Section 10.3 SG-6 | Used the 401 set. | Uses the prior regression reporting set; release scope is unchanged. |
| Section 10.3.6 and 14.4.1 | R10 signed status was current in R10 but is only a prior status in the R11 draft. | Both now state R11 draft status and preserve R10 as the current authorized revision until R11 is finalized. |
| Section 14.3 CL-02 | Required 401 prior tests. | Requires the prior regression reporting groups at 0 failed, 0 errors, 0 skipped. |
| Section 14.4 historical authorization text | Contains historical SG-0-only authorization and `no gate beyond SG-0 is open`. | Preserved as history under `Current status precedence`; current status is controlled by Sections 10.3.6 and 14.4.1. |
| File boundaries and artefacts | A-03/A-04/A-05, N-22/N-23, N-08, captures, and output folders must not be guessed. | Unchanged. Exact A-04/A-05 paths remain in the accepted Stage 1 inventory; output/capture paths require N-08 declaration under Section 3.3.2. |
| Frozen core and historical evidence | Must remain immutable. | No frozen file, historical log, prior contract, test definition, or acceptance criterion ID was edited in the baseline files. |

## UX-2 verification mapping

| Requirement | Contract location | Existing verification |
|---|---|---|
| A4 page frame, company header, contact/page-number footer | Sections 2.2.9.1 and 5.11; V3-AC-06 | V3-T-PDF-01, V3-T-PDF-02, V3-T-PDF-07 |
| Separate customer/company blocks and frozen-balance presentation | Sections 2.2.9.2 and 2.2.9.4; V3-AC-07/08 | V3-T-PDF-03, V3-T-PDF-04, V3-T-PDF-06, V3-T-PDF-08 |
| Fixed signature/stamp grid | Sections 2.2.9.3 and 2.2.9.4; V3-AC-09 | V3-T-PDF-05 and V3-T-PDF-07 |
| Matching/Not Matching text and visual checkboxes | Section 2.2.9.4; V3-AC-08 | V3-T-PDF-04 and the prior regression reporting set |
| Arabic RTL mirroring and unchanged amount_in_words | Sections 2.2.9.2 and 2.2.9.5; V3-AC-06/10 | V3-T-PDF-06, V3-T-PDF-07, V3-T-PDF-08 |
| Portal hierarchy and badges | Sections 2.2.9.6 and V3-AC-11 | V3-T-PTL-01, V3-T-PTL-05, V3-T-PTL-06 |
| Portal breakpoints and 44x44 targets | Sections 2.2.9.7 and V3-AC-14 | V3-T-PTL-05, V3-T-PTL-06 |
| Live C-03/C-04/C-05 evidence | Section 2.2.9.8 and Sections 12.1–12.2 | Capture register and Section 12.1.5 audit; paths require N-08/Section 3.3.2 |

## Mapping conclusion and open conditions

At the textual mapping level, no explicit file or artefact requirement is unmapped in the R11 draft. The following conditions remain open and are not hidden:

1. R11 is not architecturally approved, issued, or Owner-signed; R10 remains the sole authorized revision.
2. The corrected Security 40/overlapping-group matrix and all R11 editorial dispositions require architectural approval and Owner-signed R11 adoption.
3. Exact A-04/A-05 paths must be verified in the accepted Stage 1 inventory; they were not printed in the contract and were not guessed.
4. The company logo and contact details need an authorized existing data/asset source. If none is declared in Stage 1 inventory or N-08, SG-3 remains BLOCKED.
5. Output and capture paths must be declared in N-08 before creation and approved in the applicable gate directive under Section 3.3.2.
6. No SG-3 execution directive has been issued. Product Acceptance, Phase Closure, Commercial Release Readiness, and Final Architectural Closure remain NOT DECLARED.

## Mechanical verification

- Reverse application of every R11 operation reproduced the exact R10 bytes.
- Identifier preservation passed: no existing identifier was removed and no new identifier was introduced.
- BOM and CRLF were preserved in the R11 draft; no bare LF line endings were introduced.
- The R10 authorized file and all R9/R10 draft/change-list historical files remain unchanged in the baseline branch.
