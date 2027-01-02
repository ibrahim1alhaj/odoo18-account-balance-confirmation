# CONTRACT-SG3-UX2-PDF-PORTAL-001
## SG-3 UX-2 PDF & Portal — Independent Contract

**Status:** DRAFT FOR ARCHITECT REVIEW — NOT ISSUED — EXECUTION NOT AUTHORIZED
**Revision:** REVIEW DRAFT 2 — FIVE ARCHITECTURAL NOTES INCORPORATED; STILL NOT AUTHORIZED
**Contract identifier:** CONTRACT-SG3-UX2-PDF-PORTAL-001
**Project:** `account_balance_confirmation`
**Target version:** `18.0.3.0.0`
**Historical reference:** `CONTRACT-V3-COMMERCIAL-UX-001` — R10, preserved unchanged
**Central reference:** `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001`
**Official SG-3 decision source SHA-256:** `7b99aa081c8c326872fae35757381d12df6f6f86fd7fe671a661f18b0bf1fd58`
**Stage 1 inventory source SHA-256:** `0b1b93c1dfd6ad3ae916ab3eeef22bb53bb1e4f707ecf54b01e30e08eeaa1d1a`
**Supplied historical N-08 SHA-256:** `5c0b141390155b024b667439b2ecac9d72e9d3062787496191b1686aab794bca`
**Architect final approval:** NOT GRANTED
**Owner signature:** NOT SIGNED
**Executive Manager SG-3 directive:** NOT ISSUED

This document is a complete review draft prepared for Architect review. It is not the issued final contract, not an Owner-signed copy, and not an execution directive. Proposed N-08 declarations and future test specifications become effective only through the approval sequence in Section 14.

## 1. Contract Identity & Authority

1.1 This contract independently governs **SG-3 — UX-2 PDF & Portal** only. It does not repeat the R1–R10 history and does not amend R10.

1.2 Authority remains sequential: Executive Manager issuance of the corrected contract; Architect review of the exact final text and file boundaries; Owner signature of the matching version; SHA-256 recording and preservation of the signed copy; and a specific Executive Manager SG-3 directive. The Executor may start only after receiving that directive.

1.3 This review draft does not satisfy any of those future steps. No file creation, source modification, test run, database access, service, capture, or delivery is authorized by it.

1.4 Status vocabulary follows R10: `PASS`, `FAIL`, `BLOCKED`, `UNVERIFIED`, `NOT DECLARED`, `CLOSED`, and `AUTHORIZED`. Missing raw evidence is never promoted to `PASS` by narrative.

## 2. Architectural References

| Reference | Binding use | Limitation |
|---|---|---|
| R10 `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` | Historical baseline, file boundaries, acceptance criteria, evidence and gate rules | Preserved unchanged; conflicts require explicit contractual amendment |
| R10 delivered SHA-256 `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05` | Identifies the R10 reference copy | Not a hash of this draft |
| `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001` | Independent gate-contract structure and quality principles | Structural approval only |
| Official SG-3 decision, source SHA-256 `7b99aa081c8c326872fae35757381d12df6f6f86fd7fe671a661f18b0bf1fd58` | A-05 boundary, required corrections, test matrix and approval sequence | Conditional architectural approval; no execution approval |
| Supplied `STAGE1_INVENTORY.sha256.txt`, SHA-256 `0b1b93c1dfd6ad3ae916ab3eeef22bb53bb1e4f707ecf54b01e30e08eeaa1d1a` | Baseline paths, sizes and fingerprints; 75/75 rows matched to the V2 archive during this review | Baseline discovery evidence; live execution-tree re-verification is still required |
| Supplied historical N-08, SHA-256 `5c0b141390155b024b667439b2ecac9d72e9d3062787496191b1686aab794bca` | Historical SG-1/SG-2 change-control context | It is not an SG-3 addendum and records SG-3 as not open |
| Approved V2 archive `account_balance_confirmation-18.0.2.0.0.zip` | Immutable baseline identity | SHA-256 `c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29`; no V2 modification |
| `AGENTS-V2-1.md` | Engineering, evidence and role controls | No control is waived |

## 3. Scope — UX-2 PDF & Portal

3.1 In scope are visual, structural and presentation improvements to:

- the English PDF report in `account_balance_confirmation/report/account_balance_confirmation_report.xml`;
- the Arabic PDF report in `account_balance_confirmation/report/account_balance_confirmation_report_ar.xml`;
- the partner portal confirmation page and summary card in `account_balance_confirmation/portal/templates/portal_confirmation.xml`;
- the associated SG-3 tests, live Odoo verification, visual evidence and independent audit.

3.2 `portal_home.xml` is expressly excluded from SG-3. No modification to `account_balance_confirmation/portal/templates/portal_home.xml` is authorized, including visual harmony with the confirmation card.

3.2.1 The A-05 change is limited to HTML/QWeb markup, CSS and visual presentation inside `account_balance_confirmation/portal/templates/portal_confirmation.xml`. It does not authorize or imply any change to routes, HTTP status codes, response bodies, token verification or lifecycle, partner permissions, record rules, controller behavior, or the shared data contract. Those invariants are verified independently by V3-T-PTL-02, V3-T-PTL-03 and V3-T-PTL-04 and the Security regression group.

3.3 Company identity in the PDF header and footer must use the standard Odoo `res.company` fields `name`, `logo`, `street`, `city`, `country_id`, `vat`, `company_registry`, `phone`, and `email`, where present on the target record, or a local asset expressly declared in the accepted Stage 1 inventory or N-08. An empty or unavailable field is omitted without assuming, inferring, or inserting a placeholder value. No external asset, network resource, new field or new data source is assumed. Actual company values and the empty-field disposition must be read and recorded during authorized execution in `docs/output/V3-COMMERCIAL-UX-001/SG-3/SG3_COMPANY_IDENTITY_RECORD.md`; they are not invented in this contract.

3.4 The work includes data ordering, visual hierarchy, readability, responsive presentation, clear confirmation versus dispute presentation, and preservation of existing accounting and security behavior.

3.5 SG-3 does not open final SG-2 acceptance, SG-4, SG-5, SG-6, Product Acceptance, Phase Closure, Commercial Release Readiness or Final Architectural Closure.

## 4. Explicit Exclusions

4.1 SG-3 excludes redesign of balance computation, token lifecycle, partner permissions, document states, and send/confirm/objection logic. Any change affecting those constants requires a separate architectural change.

4.2 No change is authorized to controllers, routes, report actions, template identifiers, template-selection logic, the shared data contract, field meanings or values, signature field lists, accounting results, security rules, environment configuration, database rules, or any file outside the approved Change Set.

4.3 Frozen Core files, accepted V2 files, V1 tests, frozen tests and assertions are not modified. `portal_home.xml` is not modified. No new CSS/SCSS file, asset bundle, assets key or manifest registration is authorized for report or portal styling.

4.4 No previous gate evidence is reused as new SG-3 success evidence. No mockup, composite, recolored screenshot, real customer data, real partner/reference/token/signature image or full token is acceptable evidence.

## 5. Frozen Core & Change Boundaries

5.1 The following baseline values were verified against the supplied Stage 1 inventory and the V2 archive. They are before-edit reference values, not after-edit fingerprints.

| ID | Exact baseline path | Before SHA-256 | Boundary |
|---|---|---|---|
| A-03 | `tests/__init__.py` | `752f3f60282a4b83cb4a57885a99eaba8c63303e98f9803d83a7617b44f1a038` | Append-only import lines only |
| A-04 EN | `account_balance_confirmation/report/account_balance_confirmation_report.xml` | `0cfbb23b3892fa5ef5ff7494608ee930def1506bc724943bab3f3df44cd38aec` | Markup/style only; template ID, action and data contract unchanged |
| A-04 AR | `account_balance_confirmation/report/account_balance_confirmation_report_ar.xml` | `5fe31875cf23ed50a84f6392e535a54d0094eb6f769a77e2a58440f1bf03c064` | Markup/style only; template ID, action and data contract unchanged |
| A-05 | `account_balance_confirmation/portal/templates/portal_confirmation.xml` | `129cdfcc383bb51fc8d45f5210ef2511797aa5f6ff8ce662fab5c05e75a4e1f4` | HTML/QWeb markup, CSS and visual presentation only; routes, HTTP status codes, response bodies, tokens, permissions, controller behavior and data contract unchanged |
| Read-only controller | `account_balance_confirmation/controllers/portal.py` | `fa6a45e2f44b21c3e916e42816a1b376724ba8eebe90d7bb2e2a387ebacb2d37` | Must remain unchanged |
| Excluded portal home | `account_balance_confirmation/portal/templates/portal_home.xml` | `a21a9cfa21edd5ade013209dc7db920c4deabff0a0318dfb08887e0e8559a17c` | Outside SG-3; must remain unchanged |
| Security baseline | `account_balance_confirmation/security/ir.model.access.csv` | `631a1137f25abfea838f6d19928c669614bbf3187769c6a0279bc927c78fe86f` | Must remain unchanged |

5.2 Every authorized modified file must receive a before/after diff and a new SHA-256 immediately after the authorized modification and before delivery. An after-hash is not available before execution and is not fabricated here. A missing after-hash blocks acceptance.

5.3 Frozen Register and P1-F comparisons remain byte-for-byte except only for changes expressly authorized by A-01 through A-05 at their applicable gate, with the A-02/A-03 limitation to added import lines and a documented diff and before/after fingerprint pair for each authorized change. An unexplained difference is `BLOCKED`.

5.4 R10 Section 3.3.2 remains the only output/evidence exception. It requires an expressly declared output directory, exact paths or a bounded unambiguous pattern in N-08 before creation, Owner and Executive Manager gate approval before generation, an evidence inventory and integrity manifest, SHA-256/provenance/verification records, and output confined to the declared directory and scope.

## 6. Authorized File Change Set

**Draft rule:** the source rows below define the proposed SG-3 write-set. They do not prove that a file exists, has been modified, or has passed a test. Output declarations are separately labelled as proposed in Section 11.

| ID | Exact path | Purpose | Change type | Scope | Test mapping | Manifest | Fingerprint | Frozen status |
|---|---|---|---|---|---|---|---|---|
| A-03 | `tests/__init__.py` | Append-only registration of N-22 and N-23 through import lines only | Modify | UX-2 only | G2 and G3 registration | Append-only import lines for N-22/N-23 only; no other line changed, removed, reordered, or registered | Before hash in Section 5; after hash required | Frozen except authorized additive exception |
| A-04 EN | `account_balance_confirmation/report/account_balance_confirmation_report.xml` | English PDF visual markup/style | Modify only after final contract approval | UX-2 only | V3-T-PDF-01 to V3-T-PDF-08 | Existing registration; no new data key | Before hash in Section 5; after hash required | Frozen except confirmed A-04 visual change |
| A-04 AR | `account_balance_confirmation/report/account_balance_confirmation_report_ar.xml` | Arabic PDF visual markup/style | Modify only after final contract approval | UX-2 only | V3-T-PDF-01 to V3-T-PDF-08 | Existing registration; no new data key | Before hash in Section 5; after hash required | Frozen except confirmed A-04 visual change |
| A-05 | `account_balance_confirmation/portal/templates/portal_confirmation.xml` | Portal confirmation page and summary-card HTML/QWeb markup, CSS and visual presentation | Modify only after final contract approval | UX-2 only | V3-T-PTL-01 to V3-T-PTL-06 | Existing registration; no route, status-code, response-body, token, permission, controller or data-contract change | Before hash in Section 5; after hash required | Frozen except confirmed A-05 visual change |
| A-08 | N/A — no separate stylesheet file | Styling boundary inside confirmed A-04/A-05 only | No file change | UX-2 only | PDF and portal visual tests | No asset bundle, assets key or new CSS/SCSS registration | N/A | Boundary only |
| N-22 | `tests/test_v3_pdf_render.py` | Group G2 PDF render tests | Create after authorization; verify current existence first | UX-2 only | V3-T-PDF-01 to V3-T-PDF-08; V3-AC-06 to V3-AC-10 | Not registered; import through A-03 | Required at creation | New test file; not Frozen Core |
| N-23 | `tests/test_v3_portal_ux.py` | Group G3 portal UX tests | Create after authorization; verify current existence first | UX-2 only | V3-T-PTL-01 to V3-T-PTL-06; V3-AC-11 to V3-AC-14 | Not registered; import through A-03 | Required at creation | New test file; not Frozen Core |
| N-08 | `docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md` | SG-3 addendum for change set, output declarations and gate evidence | Append only after final approval; do not alter historical entries | UX-2 only | Audited under R10 Section 14.2; no unit test applies | Not registered | Before/after hashes required | Contractual change-control record |
| N-20 | `docs/screenshots/capture-register.md` | Append SG-3 capture metadata without overwriting V2 history | Modify only through approved evidence change control | UX-2 captures only | V3-T-DOC-01 and R10 capture audit | Not registered | Before/after hashes required | Controlled evidence register |
| N-09 | `docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md` | Internal unified evidence bundle reference | Update only through approved SG-3 evidence change control | UX-2 internal evidence | R10 Section 14.2 audit; no unit test applies | Not registered | Required | Internal audit evidence; excluded from commercial delivery |

No change is authorized to `account_balance_confirmation/portal/templates/portal_home.xml`.

## 7. Functional Acceptance Matrix

7.1 Each criterion requires raw evidence. A narrative statement or summary count without raw output is `UNVERIFIED`.

| Criterion | Functional requirement | Verification |
|---|---|---|
| V3-AC-06 | English PDF is LTR; Arabic PDF is RTL with mirrored margins and column order. Both existing QWeb template identifiers, current report actions, one data contract and template-selection logic are retained. | V3-T-PDF-01, V3-T-PDF-02 |
| V3-AC-07 | Customer data and company approval blocks are distinct in both languages, with no interleaved field. | V3-T-PDF-03 |
| V3-AC-08 | Result is stated as `Matching` or `Not Matching` in text plus a visual marker; matching-suite behavior is unchanged from baseline. | V3-T-PDF-04 and the prior regression reporting set; historical SQL caveat remains separately disclosed |
| V3-AC-09 | Signature and stamp areas are present and labelled in both languages; no full token appears anywhere in the PDF. | V3-T-PDF-05 |
| V3-AC-10 | For the same record, language and currency settings, the V3 `amount_in_words` string equals the V2 string character-for-character; content/data/direction stability and intended visual improvements are reviewed separately. | V3-T-PDF-06 (text), V3-T-PDF-07 (content/data/direction stability and visual-improvement documentation), V3-T-PDF-08 (amount and currency) |
| V3-AC-11 | Portal summary card presents reference, date, currency, balance and state with unchanged field meanings and no data-contract change. | V3-T-PTL-01 |
| V3-AC-12 | `controllers/portal.py` matches its Stage 1 fingerprint and every portal route returns the same status code and response body as baseline for a fixed request set. | V3-T-PTL-02, V3-T-PTL-03; live re-verification required |
| V3-AC-13 | Token verification and portal permissions are unchanged. Security regression evidence is independent of visual tests. | V3-T-PTL-04 and the Security group of the prior regression reporting set; new SG-3 raw evidence required |
| V3-AC-14 | No horizontal overflow at 360, 768, 1024 and 1440 px; interactive targets are at least 44×44 px; text is readable in both languages. | V3-T-PTL-05, V3-T-PTL-06 |

7.2 Acceptance requires all three layers: **Functional**, **Visual**, and **Business UX**. Technical test passage alone is insufficient.

## 8. Visual & Commercial Acceptance Matrix

| Layer | Requirement | Required proof |
|---|---|---|
| Product first | No visual improvement displays incomplete functionality or claims a nonexistent capability. | Live functional check alongside each visual capture |
| Sales/audit separation | No Feature IDs, Disclosure IDs, Acceptance Criteria IDs, test names, audit codes, filenames or components appear in customer UI. | EN/AR live interface inspection and captures |
| Live verification | Report and portal are inspected inside actual Odoo at the tested version. | Live run record, captures, register and raw evidence |
| Delivery purity | Internal audit files, contracts and logs are excluded from the customer commercial archive. | Commercial versus internal delivery inventory |
| Business vision | Acceptance requires perceptible visual and functional quality, not only technical test passage. | Business UX review by the authorized reviewer |
| Financial document quality | PDF looks like a trustworthy business document, not a technical printout or test screen. | EN/AR PDF inspection and C-03/C-04 captures |
| PDF identity | Clear company and counterparty identity, report date, balance and currency; header/footer use the Section 3.3 `res.company` fields and omit empty values without inference. | EN/AR PDF inspection and company-source record |
| PDF hierarchy | Balance to confirm is visually distinct; accounting, signature and acknowledgment order is logical. | EN/AR PDF inspection |
| PDF language/layout | Arabic RTL has no overlap, incorrect mirroring, number reversal or clipping; EN/AR structure is consistent with language-specific behavior; spacing, typography, margins and tables are balanced. | A4 PDF review at the tested version |
| PDF content purity | No internal technical elements or unnecessary data are shown; signature and stamp areas are usable. | EN/AR content inspection |
| Portal reason and balance | Reason for the confirmation request and balance, currency, date and state are clear. | EN/AR portal inspection |
| Portal action clarity | Confirmation and dispute are clearly distinguished; only necessary fields appear per step; buttons have clear commercial labels and success/error messages are clear. | Live confirmation and dispute scenarios |
| Portal presentation | No crowded cards, broken text or displayed code; desktop and mobile are usable at 360, 768, 1024 and 1440 px; targets are at least 44×44 px. | Desktop/mobile live captures and interaction evidence |
| Portal safety | Access and permissions remain safe and no other partner's data leaks. | Portal Security and regression evidence |

## 9. Test Groups & Exact Test Paths

9.1 R10 supplies these new-test rows and minima:

| Group | Exact path | Tests | Coverage |
|---|---|---:|---|
| G2 PDF | `tests/test_v3_pdf_render.py` — N-22 | 8 | V3-T-PDF-01 to V3-T-PDF-08; V3-AC-06 to V3-AC-10 |
| G3 Portal | `tests/test_v3_portal_ux.py` — N-23 | 6 | V3-T-PTL-01 to V3-T-PTL-06; V3-AC-11 to V3-AC-14 |

9.2 Appendix A defines the required specification and expected result for each test. These are **planned implementations for the Executor after signature and directive**, not existing tests, executed tests or passing results.

9.2.1 The V3-T-PDF-07 definition above is a **proposed correction for Architect review**: it measures content, data and direction stability and overlap with documented intended visual improvements, rather than requiring visual identity with V2. Because this changes an acceptance-test definition, it is not effective until the Architect approves the final text.

9.3 The corrected historical reporting matrix is V1 `95`, Full `205`, P3 `15`, P4 `25`, Security `40`. The groups may overlap and their arithmetic sum is not an independent-test total. Historical R10 references to `61` and `401` remain historical and are not current SG-3 counts.

9.4 Historical R6 Full and P4 logs contain SQL `ERROR` duplicate-key lines while their runner summaries report `0 failed, 0 error(s)`. The R7 supplement records `SQL_ERROR_ADJUDICATION=UNVERIFIED`. These logs are historical only and are not SG-3 execution evidence. Final regression acceptance requires a documented joint Owner/Executive Manager adjudication and new SG-3 raw runs; this draft does not declare the caveat resolved.

9.5 Exact SG-3 run commands are not invented in this contract. Before execution, the Executor must discover the actual environment and record the exact commands, ports, database names, test tags, raw-output paths and run identifiers in the approved N-08 addendum. Credential material must not be copied into the contract or evidence.

## 10. Execution Environment & Safety

10.1 This draft authorizes no service, database access, test, network request, capture or file modification. Any later authorized local service must be loopback-only and isolated; no public exposure, tunnel, relay, proxy, reverse forwarding, broad listener or production connection is permitted.

10.2 After separate authorization, execution must use a verified direct extraction of the approved V2 baseline and an isolated test database. The V2 archive identity must be recomputed before extraction. Production data and production configuration are out of scope.

10.3 Captures must come from the running module at the tested version. No mockup, design file, edited composite, recolored screenshot, real customer data, real partner/reference/token/signature image or full token is permitted. Retouching is limited to cropping and browser-chrome removal without changing captured content.

10.4 Any out-of-scope difference, failed precondition, unexplained fingerprint difference or missing raw evidence stops the gate and is reported; it is not hidden to obtain a pass.

## 11. Evidence Requirements & Proposed SG-3 N-08 Declarations

11.1 The supplied N-08 is historical SG-1/SG-2 material and is not an SG-3 authorization. Before any SG-3 output is created, an SG-3 addendum must be appended to `docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md`, approved and hashed. The declarations below are **proposed for Architect review**, not existing N-08 entries and not authorization to create files. The SG-3 addendum must not expand the approved file change set in Section 6 or authorize any path outside it. A-03 is strictly limited to append-only import lines for N-22 and N-23; no existing line may be changed, removed, reordered, or used to register another file.

11.2 Proposed capture declarations under `docs/screenshots/` are:

| Capture ID | Proposed exact path | Language | Viewport / format |
|---|---|---|---|
| C-03 | `docs/screenshots/sg3-c-03-en-a4.png` | EN | A4 |
| C-03 | `docs/screenshots/sg3-c-03-ar-a4.png` | AR | A4 |
| C-04 | `docs/screenshots/sg3-c-04-en-a4.png` | EN | A4 |
| C-04 | `docs/screenshots/sg3-c-04-ar-a4.png` | AR | A4 |
| C-05 | `docs/screenshots/sg3-c-05-en-1440.png` | EN | 1440 px |
| C-05 | `docs/screenshots/sg3-c-05-en-360.png` | EN | 360 px |
| C-05 | `docs/screenshots/sg3-c-05-ar-1440.png` | AR | 1440 px |
| C-05 | `docs/screenshots/sg3-c-05-ar-360.png` | AR | 360 px |

Every capture must be appended to N-20 with file path, screen, language, viewport width, module version, capture date and SHA-256. Original V2 captures remain unchanged.

11.3 Proposed internal evidence declarations under `docs/output/V3-COMMERCIAL-UX-001/SG-3/` are:

| Proposed exact path | Required content |
|---|---|
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/SG3_TEST_COMMAND_REGISTER.md` | Actual test inventory, exact commands, environment identity, run IDs and raw-output paths |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/raw/G2.log` | Unmodified G2 raw output |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/raw/G3.log` | Unmodified G3 raw output |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/raw/REGRESSION.log` | Unmodified SG-3 regression raw output and count recomputation |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/raw/LIVE_UX.log` | Live Odoo UX verification record |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/SG3_COMPANY_IDENTITY_RECORD.md` | Authorized `res.company` source for `name`, `logo`, `street`, `city`, `country_id`, `vat`, `company_registry`, `phone`, and `email`, including empty-field omission and asset provenance, without credentials |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/SG3_FEATURE_DISCLOSURE_MAP.md` | Internal claim/feature/disclosure/acceptance/test/evidence mapping |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/CL09_INDEPENDENT_AUDIT.md` | Independent CL-09 audit report |
| `docs/output/V3-COMMERCIAL-UX-001/SG-3/SG3_EVIDENCE_BUNDLE.md` | SG-3 internal evidence bundle |

11.4 Each generated file must be included in the N-08 evidence inventory and integrity manifest with SHA-256, provenance, timestamp, module version and verification record. Output remains inside the declared directory and authorized gate scope.

11.5 Commercial outputs are limited to customer-facing PDF and portal presentation and approved commercial artefacts. Contracts, test logs, audit reports, governance records, internal identifiers and evidence bundles are internal-only and are excluded from the commercial delivery package.

## 12. Independent Audit & Acceptance

12.1 CL-09 means acceptance of the independent audit report. The Manager audits the SG-3 bundle without modifying it, recomputes every count and fingerprint from raw files, records every contradiction and limitation, and closes with three lists: what matched, what did not match, and what requires an Architect decision.

12.2 The proposed CL-09 output is `docs/output/V3-COMMERCIAL-UX-001/SG-3/CL09_INDEPENDENT_AUDIT.md`, internal-only. Its scope includes file boundaries, before/after fingerprints, test commands and raw counts, Functional/Visual/Business UX evidence, Feature/Disclosure mapping, capture metadata, commercial/internal separation, and the historical SQL caveat status.

12.3 CL-09 is not accepted by this draft. SG-3 acceptance requires all applicable Functional, Visual and Business UX criteria to pass with evidence, all file-boundary and fingerprint checks to pass, CL-09 to be accepted by the authorized Owner/Executive Manager process, and all open factual preconditions to be resolved.

12.4 No acceptance by this draft declares Product Acceptance, Phase Closure, Commercial Release Readiness, Final Architectural Closure or final SG-2 acceptance.

## 13. Change Control

13.1 Any change to a path, test name/count, acceptance criterion, regression reference, file boundary or gate order requires explicit architectural review and the applicable contract amendment before the change is made. No silent mutation is permitted.

13.2 R10, R9, R8, historical logs, V2 evidence, the supplied historical N-08 and the separate R11 draft/PR #7 are not modified by this package. Historical references remain historical; current precedence must be stated expressly in the issued contract.

13.3 Every created or modified source/test file must have its Change Set row completed before creation or modification, including exact path, purpose, change type, scope, test mapping, manifest state, before/after fingerprints and frozen status. Evidence outputs must additionally satisfy R10 Section 3.3.2.

13.4 Historical `UNVERIFIED` items are preserved as such. In particular, the SQL adjudication and incomplete R8 claim-to-feature mapping are not silently resolved by drafting this contract.

## 14. Gate Status & Closure

| Item | Current status in this review draft |
|---|---|
| R10 | Preserved unchanged as historical reference |
| Modular gate contracts | Approved architecturally in principle; final SG-3 text requires Architect review |
| SG-1 | `CLOSED — ACCEPTED` |
| SG-2 | `INCOMPLETE — FINAL ACCEPTANCE DEFERRED` |
| SG-3 | `DRAFT FOR ARCHITECT REVIEW — CONTRACT REVISION REQUIRED; EXECUTION NOT AUTHORIZED` |
| SG-4 | `NOT OPEN` |
| Product Acceptance | `NOT DECLARED` |
| Phase Closure | `NOT DECLARED` |
| Commercial Release Readiness | `NOT DECLARED` |
| Final Architectural Closure | `NOT DECLARED` |

14.1 Before final issuance and execution, the following must be completed:

1. Architect review of this exact draft, including A-04/A-05 boundaries, exclusion of `portal_home.xml`, the proposed V3-T-PDF-07 correction, and the Section 3.3 company-field rules.
2. Approval and hashing of the SG-3 N-08 addendum before any output creation.
3. Executor implementation of N-22/N-23, exact commands and raw-output records after signature and directive.
4. Authorized read-only verification of the `res.company` identity source, the Section 3.3 field list and empty-field omission, and any declared local asset.
5. Documented joint adjudication of the historical SQL caveat and completion of the governing Feature/Disclosure mapping without erasing historical `UNVERIFIED` items.
6. CL-09 independent audit acceptance after execution evidence exists.
7. Owner signature of the matching final version, SHA-256 recording and preservation, and a specific Executive Manager SG-3 directive.

14.2 This draft neither issues nor implies an SG-3 execution directive.

## Appendix A — Detailed N-22 and N-23 Specifications

These specifications define what the Executor must implement after authorization. Expected results are acceptance criteria, not claims of current test existence or passage.

### A.1 G2 — `tests/test_v3_pdf_render.py` — 8 tests

| Test ID | Required function | Expected result |
|---|---|---|
| V3-T-PDF-01 | Verify English report direction, template identity and shared data contract | English PDF is LTR; `report_balance_confirmation`, its action and the shared data contract are unchanged |
| V3-T-PDF-02 | Verify Arabic report direction and mirrored layout | Arabic PDF is RTL with mirrored margins and column order; `report_balance_ar`, its action and the shared data contract are unchanged |
| V3-T-PDF-03 | Verify separation of customer and company approval blocks in EN and AR | The two blocks are distinct with no interleaved field in either language |
| V3-T-PDF-04 | Verify Matching/Not Matching text and visual marker and baseline matching behavior | Both states are explicit in text and visual marker; matching behavior is unchanged; historical SQL caveat is not treated as a pass |
| V3-T-PDF-05 | Verify signature/stamp areas and token display | Signature and stamp areas are present and labelled in EN/AR; no full token appears |
| V3-T-PDF-06 | Compare produced `amount_in_words` strings for the same record, language and currency | V3 and V2 strings are character-for-character identical; the text result is reported separately |
| V3-T-PDF-07 | Verify content, data and direction stability and the absence of overlap with documented intended visual improvements | Produced content, data values and EN/AR direction remain stable; intended visual changes are documented separately; no overlap, clipping or broken wrapping occurs; visual identity with V2 is not required; result is independent of V3-T-PDF-06 |
| V3-T-PDF-08 | Verify amount, currency and their visual representation | Amount and currency settings and representation are consistent; no accounting value changes |

### A.2 G3 — `tests/test_v3_portal_ux.py` — 6 tests

| Test ID | Required function | Expected result |
|---|---|---|
| V3-T-PTL-01 | Verify portal summary-card data display | Reference, date, currency, balance and state are present with unchanged field meanings and no data-contract change |
| V3-T-PTL-02 | Verify controller fingerprint | `controllers/portal.py` remains byte-identical to the Stage 1 baseline fingerprint |
| V3-T-PTL-03 | Verify fixed-request route invariance for confirmation and dispute paths | Each route returns the baseline status code and response body for the fixed request set |
| V3-T-PTL-04 | Verify token verification, portal permissions and independent Security regression | Token and permission behavior is unchanged; no partner data leaks; Security regression is reported independently |
| V3-T-PTL-05 | Verify responsive layout at 360, 768, 1024 and 1440 px | No horizontal overflow; readable layout at every required width |
| V3-T-PTL-06 | Verify bilingual readability, action clarity and interactive target size | EN/AR text is readable; confirmation and dispute are visually distinct; targets are at least 44×44 px; success/error messages are clear |

## Appendix B — Feature, Disclosure and Historical SQL Mapping

| Item | Available evidence | SG-3 treatment |
|---|---|---|
| Acceptance mapping | V3-AC-06 to V3-AC-14 and G2/G3 mappings in Sections 7 and 9 | Contractual mapping defined; execution evidence remains future |
| Feature IDs | The supplied historical N-08 SG-2 content contains stable IDs `F-01` to `F-10`, but R10 Section 11.2 does not provide a complete claim-to-feature table | SG-3 mapping to V3-AC-06 to V3-AC-14 is `UNVERIFIED` until the governing register is supplied; no Feature ID is invented |
| Disclosure IDs | R10 Section 11.1 preserves `LIM-A`, `L-2 / IDR-11`, `L-3`, `L-5`, and `BAC/00120` to `BAC/00122` | Preserve the records and their internal separation; no disclosure is represented as resolved without technical change, test and independent ratification |
| L-3 | R10 describes chunk-failure evidence as using the test-only context seam | Remains disclosed as an evidence limitation, not as a resolved defect |
| BAC/00120 to BAC/00122 | Historical records | Remain `UNVERIFIED / NOT LIVE-VERIFIED`; classification is not changed |
| SQL historical caveat | R6 Full/P4 raw logs contain duplicate-key SQL `ERROR` lines; R7 supplement marks `SQL_ERROR_ADJUDICATION=UNVERIFIED` | Historical only; not SG-3 evidence; joint adjudication and new raw regression evidence remain required |

The required internal traceability shape is `Commercial Claim → Feature ID → Disclosure ID → Acceptance Criterion → Test → Evidence`. No internal identifier may appear in customer-facing PDF or portal content.

## Appendix C — Explicit No-Change Matrix

| Protected item | Rule |
|---|---|
| `account_balance_confirmation/portal/templates/portal_home.xml` | Excluded from SG-3 and must remain byte-identical |
| `account_balance_confirmation/controllers/portal.py` | Must remain byte-identical to baseline |
| Portal routes, HTTP status codes, response bodies, tokens, permissions and shared data contract | Independent invariants; A-05 visual HTML changes must not alter them |
| Balance computation, token lifecycle, partner permissions, document states and send/confirm/objection logic | No redesign or behavioral change |
| V2 archive, manifests, checksums, captures and historical logs | Preserved unchanged |
| V1 tests, frozen tests and assertions | No modification or weakening |
| Security XML and `security/ir.model.access.csv` | No modification |
| Commercial documents D-01 to D-10 and internal traceability records | No SG-3 commercial-document rewrite; internal mapping remains preserved |
| SG-2, SG-4, SG-5 and SG-6 scope | Not opened or advanced by SG-3 |
