# SG-3 UX-2 PDF & Portal — Independent Execution Contract

**Draft document:** `SG3-UX2-PDF-PORTAL-CONTRACT-DRAFT.md`
**Working reference:** SG3-UX2-PDF-PORTAL (draft label only; final contract ID and path are not assigned)
**Status:** DRAFT — APPROVAL PRECONDITIONS OPEN; NOT AUTHORIZED FOR EXECUTION OR DELIVERY TO THE EXECUTOR
**Project:** `account_balance_confirmation`
**Target version:** `18.0.3.0.0`
**Historical reference:** `CONTRACT-V3-COMMERCIAL-UX-001` — R10, preserved unchanged
**Central decision:** `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001`
**Source decision SHA-256:** `ca8629ed7ab63811b6e12fa93107fb925d2bb96ceac051ab8d16c3cad49a30eb`
**Owner signature:** NOT SIGNED
**Executive Manager SG-3 directive:** NOT ISSUED

This is a review draft of the independent SG-3 contract required by the central architectural decision. It is not an execution directive, does not amend R10, and does not authorize any file creation, modification, test run, service, database access, capture, or delivery.

## 1. Contract Identity & Authority

1.1 This contract is the proposed independent, short execution contract for **SG-3 — UX-2 PDF & Portal**. It is self-contained for that scope and linked to the central architectural reference.

1.2 R10 remains the preserved historical reference. This draft does not replace, cancel, weaken, or silently edit R10. The final contract ID, canonical path, revision, and authorized copy must be assigned through the approval procedure.

1.3 Authority is sequential and cumulative: final central architectural decision; independent contract; review against R10 and deferred SG-2; review of all references and matrices; Architect final text and file-boundary review; Owner signature of the matching version; SHA-256 recording and preservation of the signed copy; and finally a specific Executive Manager SG-3 directive.

1.4 No authority to execute exists in this draft. Missing evidence is `BLOCKED` or `UNVERIFIED`, never `PASS` by assumption. The status vocabulary of R10 applies: `PASS`, `FAIL`, `BLOCKED`, `UNVERIFIED`, `NOT DECLARED`, `CLOSED`, and `AUTHORIZED` have their contractual meanings.

## 2. Architectural References

| Reference | Use in this draft | Limitation |
|---|---|---|
| R10 `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` | Historical baseline, file enumeration, acceptance criteria, evidence and gate rules | Preserved unchanged; not edited by this draft |
| R10 delivered SHA-256 `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05` | Identifies the R10 reference copy | Not a hash of this SG-3 draft |
| R10 canonical SHA-256 `4d1d8380d656905f268ebdc518fbb1367adf6589b2dee66bb926dc4c320464d2` | Canonical R10 reference | Not a hash of this SG-3 draft |
| `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001` | Modular contract structure, SG-3 scope, quality standards, approval sequence | Source Arabic decision is architecturally approved in principle; English copy remains a draft |
| `ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001` | SG-2 remains incomplete and final acceptance is deferred | No SG-2 or storefront work is opened by SG-3 |
| `AGENTS-V2-1.md` | Governing engineering and evidence controls | Conflicts are escalated; no control is waived |
| Approved V2 archive `account_balance_confirmation-18.0.2.0.0.zip` | Baseline identity and read-only comparison reference | SHA-256 `c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29`; not permission to modify V2 |
| R7 raw security evidence | Corrected historical security matrix: 40 unique tests in five classes, with 0 failed, 0 errors and zero `SKIP:` events | Historical evidence only; final SG-3 regression references and counts require explicit review |

R10 contains inherited historical wording such as `401` and `61` in regression references. This draft does not silently rewrite or rely on those wording as a current count. The final SG-3 contract must expressly reconcile the current regression matrix against the approved corrected evidence before approval.

## 3. Scope — UX-2 PDF & Portal

3.1 In scope are visual, structural, and presentation improvements to:

- the Arabic and English balance-confirmation PDF reports within the confirmed A-04 report templates;
- the partner portal balance-confirmation summary card within the confirmed A-05 portal template; and
- the associated SG-3 tests, evidence, and live verification required for UX-2.

3.2 The work includes data ordering, visual hierarchy, readability, responsive presentation, clear confirmation versus dispute presentation, and preservation of the existing accounting and security behavior.

3.3 The functional acceptance scope is V3-AC-06 through V3-AC-14 as mapped in Section 7, together with the required regression and live UX layers. Visual and Business UX acceptance are additional requirements, not substitutes for functional tests.

3.4 SG-3 does not open final SG-2 acceptance, SG-4, SG-5, SG-6, Product Acceptance, Phase Closure, Commercial Release Readiness, or Final Architectural Closure.

## 4. Explicit Exclusions

4.1 SG-3 excludes redesign of balance computation, token lifecycle, partner permissions, document states, and send/confirm/objection logic. Any change affecting those constants requires a separate architectural change.

4.2 No change is authorized to:

- the balance engine, amount-in-words implementation or produced string, matching/objection logic, token verification, portal permissions, controllers, routes, report actions, template identifiers, template-selection logic, or the shared data contract;
- field meanings, values, signature field lists, document states, accounting results, or security rules;
- Frozen Core files, accepted V2 files, V1 tests, frozen tests, or assertions;
- environment configuration, database rules, permissions, or any file outside the approved Change Set; and
- the V2 archive, its manifests, checksums, captures, or historical evidence.

4.3 A-08 permits visual structure and styling only inside the confirmed A-04 and A-05 templates. It does not authorize a new CSS/SCSS file, asset bundle, assets key, or manifest registration for report or portal styling.

4.4 No previous gate evidence may be reused as new SG-3 success evidence. No mockup, composite, recolored screenshot, real customer data, real partner/reference/token/signature image, or full token is acceptable evidence.

## 5. Frozen Core & Change Boundaries

5.1 R10 Sections 3.1, 3.2 and 3.3 remain the exhaustive file-boundary rule: a file not listed is not modified, and a listed file is modified only within its stated boundary. Presence in a project or evidence folder is not permission.

5.2 R10 Section 3.3.2 is the only output/evidence exception. It applies solely when all conditions hold: the output directory is expressly declared; exact paths or a bounded unambiguous pattern are declared in N-08 before creation; the gate directive is approved by both Owner and Executive Manager before generation; every file is in the evidence inventory and integrity manifest; SHA-256, provenance and verification records are preserved; and output remains inside the declared directory and gate scope. The exception never covers application source, test definitions, test registration files, frozen components, contractual baselines, or files changing behavior or acceptance criteria.

5.3 Frozen Register and P1-F comparisons remain byte-for-byte except only for changes expressly authorized by A-01 through A-05 at their applicable gate, with the A-02/A-03 limitation to added import lines and a documented diff and before/after fingerprint pair for each authorized change. An unexplained difference is `BLOCKED`.

5.4 SG-2 remains `INCOMPLETE — FINAL ACCEPTANCE DEFERRED`. No temporary corrective storefront implementation, destructive rebuild, or final SG-2 acceptance is included.

## 6. Authorized File Change Set

**Draft rule:** the rows below are proposed contractual boundaries, not evidence that the files exist, have been changed, or have passed tests. A row marked `BLOCKED` is not an authorized path and must be resolved before final approval.

| ID | Exact path | Purpose | Change type | Scope | Test mapping | Manifest | Fingerprint | Frozen status |
|---|---|---|---|---|---|---|---|---|
| A-03 | `tests/__init__.py` | Append-only registration of the new V3 test modules | Modify | UX-2 only | G2 and G3 registration | Append-only import lines; no other line changed | Required before/after | Frozen except the authorized additive exception |
| A-04 | **BLOCKED — Stage 1 inventory must enumerate the exact V2 QWeb report XML path(s)** | Visual markup/style for `report_balance_confirmation` and `report_balance_ar` | Modify only after path confirmation | UX-2 only | V3-T-PDF-01 to V3-T-PDF-08 | No new registration; existing template IDs/actions/data contract unchanged | Required | Frozen except confirmed A-04 visual change |
| A-05 | **BLOCKED — Stage 1 inventory must enumerate the exact V2 portal summary-card XML path** | Layout/style of the balance-confirmation portal summary card | Modify only after path confirmation | UX-2 only | V3-T-PTL-01 to V3-T-PTL-06 | No new registration; no route/token/permission change | Required | Frozen except confirmed A-05 visual change |
| A-08 | N/A — no separate stylesheet file | Styling boundary inside confirmed A-04/A-05 only | No file change | UX-2 only | PDF and portal visual tests | No asset bundle, assets key, or new CSS/SCSS registration | N/A | Boundary only |
| N-22 | `tests/test_v3_pdf_render.py` | Group G2 PDF render tests | Create; verify current existence before execution | UX-2 only | V3-T-PDF-01 to V3-T-PDF-08; V3-AC-06 to V3-AC-10 | Not registered; import through A-03 `tests/__init__.py` | Required | New test file; not Frozen Core |
| N-23 | `tests/test_v3_portal_ux.py` | Group G3 portal UX tests | Create; verify current existence before execution | UX-2 only | V3-T-PTL-01 to V3-T-PTL-06; V3-AC-11 to V3-AC-14 | Not registered; import through A-03 `tests/__init__.py` | Required | New test file; not Frozen Core |
| N-08 | `docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md` | Declared change set and pre-creation output/evidence declarations | Create or update only through change control | UX-2 only | Audited under R10 Section 14.2; no unit test applies | Not registered | Required | Contractual change-control record |
| N-20 | `docs/screenshots/capture-register.md` — D-10 | Capture register for required live evidence | Modify only through approved evidence change control | UX-2 captures only | V3-T-DOC-01 and R10 capture audit | Not registered | Required | Controlled evidence register |
| N-09 | `docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md` | Internal SG-3 evidence bundle | Create or update only after authorization | UX-2 internal evidence | R10 Section 14.2 audit; no unit test applies | Not registered | Required | Internal audit evidence; excluded from commercial delivery |

**Repository inspection candidates — not approved paths:** read-only inspection of the V2 archive found `account_balance_confirmation/report/account_balance_confirmation_report.xml` containing `report_balance_confirmation`, `account_balance_confirmation/report/account_balance_confirmation_report_ar.xml` containing `report_balance_ar`, `account_balance_confirmation/portal/templates/portal_confirmation.xml` containing portal confirmation card markup, and `account_balance_confirmation/portal/templates/portal_home.xml` containing the portal home balance-confirmation card. These are **unverified candidates only**. They are not represented as the Stage 1 inventory or as approved A-04/A-05 paths, and the summary-card mapping must be confirmed before use.

No capture filename is listed or authorized here. C-03, C-04 and C-05 are evidence outputs governed by R10 Sections 3.3.2 and 12, and their exact paths or bounded patterns must be declared in N-08 before creation.

## 7. Functional Acceptance Matrix

7.1 Each criterion requires raw evidence. A narrative statement or a summary count without raw output is `UNVERIFIED`.

| Criterion | Functional requirement | Verification |
|---|---|---|
| V3-AC-06 | English PDF is LTR; Arabic PDF is RTL with mirrored margins and column order. Both existing QWeb template identifiers, current report actions, one data contract, and template-selection logic are retained. | V3-T-PDF-01, V3-T-PDF-02 |
| V3-AC-07 | Customer data and company approval blocks are distinct in both languages, with no interleaved field. | V3-T-PDF-03 |
| V3-AC-08 | Result is stated as `Matching` or `Not Matching` in text plus a visual marker; matching-suite behavior is unchanged from baseline. | V3-T-PDF-04 and the expressly confirmed matching regression set; the inherited numeric reference is **BLOCKED pending final reference review** |
| V3-AC-09 | Signature and stamp areas are present and labelled in both languages; no full token appears anywhere in the PDF. | V3-T-PDF-05 |
| V3-AC-10 | For the same record, language and currency settings, the V3 `amount_in_words` string equals the V2 string character-for-character; text and visual comparisons are reported separately. | V3-T-PDF-06 (text), V3-T-PDF-07 (visual), V3-T-PDF-08 (amount and currency) |
| V3-AC-11 | Portal summary card presents reference, date, currency, balance and state with unchanged field meanings and no data-contract change. | V3-T-PTL-01 |
| V3-AC-12 | `controllers/portal.py` matches its Stage 1 fingerprint and every portal route returns the same status code and response body as baseline for a fixed request set. | V3-T-PTL-02, V3-T-PTL-03; Stage 1 fingerprint/path confirmation is **BLOCKED** |
| V3-AC-13 | Token verification and portal permissions are unchanged. | V3-T-PTL-04 and the confirmed security regression group; current reference/count is **BLOCKED pending final review**. R7 raw evidence reports 40 unique tests in five classes, not an arithmetic independent-test total |
| V3-AC-14 | No horizontal overflow at 360, 768 and 1440 px; interactive targets are at least 44×44 px; text is readable in both languages. | V3-T-PTL-05, V3-T-PTL-06 |

7.2 The final contract must identify the exact current regression set and counts. It must not silently carry forward inherited `401`/`61` wording, and it must not present the R7 security count as a sum of overlapping reporting groups.

## 8. Visual & Commercial Acceptance Matrix

Acceptance requires all three layers: **Functional**, **Visual**, and **Business UX**. The following are binding review requirements; each remains `UNVERIFIED` until live evidence is delivered.

| Layer | Requirement | Required proof |
|---|---|---|
| Product first | No visual improvement displays incomplete functionality or claims a nonexistent capability. | Live functional check alongside each visual capture |
| Sales/audit separation | No Feature IDs, Disclosure IDs, test names, Acceptance Criteria IDs, or audit codes appear in customer UI. | EN/AR live interface inspection and captures |
| Live verification | Report and portal are inspected inside actual Odoo at the tested version. | Live run record, captures, register and raw evidence |
| Delivery purity | Internal audit files, contracts and logs are excluded from the customer commercial archive. | Commercial versus internal delivery inventory |
| Business vision | Acceptance requires perceptible visual and functional quality, not only technical test passage. | Business UX review by the authorized reviewer |
| Financial document quality | PDF looks like a trustworthy business document, not a technical printout or test screen. | EN/AR PDF inspection and C-03/C-04 captures |
| PDF identity | Clear company and counterparty identity, report date, balance and currency. | EN/AR PDF inspection |
| PDF hierarchy | Balance to confirm is visually distinct; accounting, signature and acknowledgment order is logical. | EN/AR PDF inspection |
| PDF language/layout | Arabic RTL has no overlap, incorrect mirroring or clipping; EN/AR structure is consistent with language-specific behavior; spacing, typography, margins and tables are balanced. | A4 PDF review at the tested version |
| PDF content purity | No internal technical elements or unnecessary data are shown. | EN/AR content inspection |
| Portal reason and balance | Reason for the confirmation request and balance to review are clear. | EN/AR portal inspection |
| Portal action clarity | Confirmation and dispute are clearly distinguished; only necessary fields appear per step; buttons have clear commercial labels. | Live confirmation and dispute scenarios |
| Portal presentation | No crowded cards, broken text or displayed code; desktop and mobile are usable; success and error messages are clear. | Desktop/mobile live captures and interaction evidence |
| Portal safety | Access and permissions remain safe and no other partner's data leaks. | Portal Security and regression evidence |

## 9. Test Groups & Exact Test Paths

9.1 R10 supplies the following group-level paths and minima; it does not supply a per-subgroup allocation for the central decision's required groups:

| Required group | R10 source and exact path | Coverage / acceptance | Status |
|---|---|---|---|
| PDF Arabic | G2 — `tests/test_v3_pdf_render.py` (N-22) | RTL, text, numbers, balance, date and signature; R10 G2 minimum 8 tests, V3-T-PDF-01 to V3-T-PDF-08 | Path/count from R10; detailed subgroup mapping **BLOCKED pending final test inventory** |
| PDF English | G2 — `tests/test_v3_pdf_render.py` (N-22) | English, financial content and printing; no regression | Same limitation |
| PDF Layout | G2 — `tests/test_v3_pdf_render.py` (N-22) | Pages, margins, tables and wrapping; no overlap, clipping or broken layout | Same limitation |
| Portal Confirm | G3 — `tests/test_v3_portal_ux.py` (N-23) | Review and confirm balance; correct state, data and effect; R10 G3 minimum 6 tests, V3-T-PTL-01 to V3-T-PTL-06 | Path/count from R10; detailed subgroup mapping **BLOCKED pending final test inventory** |
| Portal Dispute | G3 — `tests/test_v3_portal_ux.py` (N-23) | Enter amount and reason; dispute saved without changing frozen balance | Same limitation |
| Portal Responsive | G3 — `tests/test_v3_portal_ux.py` (N-23) | Desktop/mobile reading and interaction | Same limitation |
| Portal Security | G3 — `tests/test_v3_portal_ux.py` (N-23), plus the confirmed security regression group | Partner/state access; no leakage or permission bypass | Security regression path/count **BLOCKED pending reference review** |
| Regression | Exact prior test paths and current counts are not established by this draft | Frozen accounting and security functions must not regress | **BLOCKED — Stage 1/R10 reference review required; no default count** |
| Live UX | No unit-test path; live Odoo plan and C-03/C-04/C-05 evidence | Commercial usability proven inside Odoo | Environment, data and captures **BLOCKED until separately authorized** |

9.2 R10 group-level minima are G2 = 8 and G3 = 6. No per-subgroup count is inferred. The existence of N-22/N-23 rows is not proof that the test files exist, are registered, or pass.

9.3 **Exact run commands are not supplied.** Before execution, the Executor must provide actual tests and commands, and the N-08 record must contain the exact commands and raw output paths. No command, port, database name, tag, or run identifier is invented in this draft.

## 10. Execution Environment & Safety

10.1 This draft authorizes no service, database access, test, network request, capture, or file modification. Any later authorized local service must be loopback-only and isolated; no public exposure, tunnel, relay, proxy, reverse forwarding, broad listener, or production connection is permitted.

10.2 After separate authorization, execution must use a verified direct extraction of the approved V2 baseline and an isolated test database. The V2 archive identity must be recomputed before extraction. Production data and production configuration are out of scope.

10.3 Exact commands, ports, database names, test tags, process start/stop records and run identifiers must be recorded before the run. Missing environment, data, or user evidence is `BLOCKED` or `UNVERIFIED`.

10.4 Captures must come from the running module at the tested version. No mockup, design file, edited composite, recolored screenshot, real customer data, real partner/reference/token/signature image, or full token is permitted. Retouching is limited to cropping and browser-chrome removal without changing captured content.

10.5 Any out-of-scope difference, failed precondition, unexplained fingerprint difference, or missing raw evidence stops the gate and is reported; it is not hidden to obtain a pass.

## 11. Evidence Requirements

11.1 Before any output file is created, N-08 must declare the exact expected paths or a bounded unambiguous pattern and the applicable output directory. The R10-declared locations to be evaluated for the final SG-3 contract are `docs/output/V3-COMMERCIAL-UX-001/` for internal gate evidence and `docs/screenshots/` for captures/register. This draft does not authorize creation in either location; the final contract, N-08 declaration, and Owner/Executive Manager gate directive must complete the Section 3.3.2 conditions.

11.2 Required SG-3 capture classes from R10 Section 12.2 are:

| ID | Screen | Language | Viewport |
|---|---|---|---|
| C-03 | PDF report first page with result banner and signature area | EN, AR | A4 |
| C-04 | PDF report page with approval block | EN, AR | A4 |
| C-05 | Portal summary card | EN, AR | 1440, 360 |

Every capture must be registered with file path, screen, language, viewport width, module version, date, and SHA-256. V2 captures remain unchanged and are never overwritten.

11.3 For every test group, deliver the exact command, unmodified raw output log, test count, pass/fail counts, run identifier, timestamp, module version, database name, and commit or archive identity. A summary without raw output is `UNVERIFIED`; the Manager must independently recompute every count.

11.4 The internal evidence bundle is N-09 at `docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md`, subject to final authorization. It includes contract identity/hash, Stage 1 inventory, change set, frozen-register comparison, raw test outputs and counts, install/upgrade evidence where applicable, capture register, claims/disclosure tables, open items, and `NOT DECLARED` statements.

11.5 Internal audit and governance records are delivered only through the internal audit channel and are excluded from the commercial delivery package. Commercial delivery contains only customer-facing commercial artefacts.

## 12. Independent Audit & Acceptance

12.1 The auditor must independently inspect raw evidence and recompute counts. The Executor's summary does not override raw evidence. Missing or irreconcilable evidence remains `BLOCKED` or `UNVERIFIED`.

12.2 SG-3 acceptance requires all applicable Functional, Visual, and Business UX criteria to pass with evidence, all file-boundary and fingerprint checks to pass, and all open preconditions to be resolved. Technical test passage alone is insufficient.

12.3 No acceptance by this draft declares Product Acceptance, Phase Closure, Commercial Release Readiness, Final Architectural Closure, or final SG-2 acceptance.

## 13. Change Control

13.1 Any change to a path, test name/count, acceptance criterion, regression reference, file boundary, or gate order requires explicit architectural review and the applicable contract amendment before the change is made. No silent mutation is permitted.

13.2 R10, R9, R8, historical logs, V2 evidence, and the separate R11 draft/PR #7 are not modified by this package. Historical references remain historical; current precedence must be stated expressly in the final contract.

13.3 Every created or modified source/test file must have its Change Set row completed before creation or modification, including exact path, purpose, change type, scope, test mapping, manifest state, fingerprint, and frozen status. Evidence outputs must additionally satisfy R10 Section 3.3.2.

13.4 The final contract must include a fingerprint preservation plan for source files, tests, evidence, captures, and the signed contract copy. Commercial and internal delivery inventories must remain separate.

## 14. Gate Status & Closure

| Item | Current status in this draft |
|---|---|
| R10 | Preserved unchanged as historical reference |
| Modular gate contracts | Approved architecturally in principle |
| SG-1 | `CLOSED — ACCEPTED` |
| SG-2 | `INCOMPLETE — FINAL ACCEPTANCE DEFERRED` |
| SG-3 | Independent contract draft; approval preconditions open; execution `BLOCKED` |
| SG-4 | `NOT OPEN` |
| Product Acceptance | `NOT DECLARED` |
| Phase Closure | `NOT DECLARED` |
| Commercial Release Readiness | `NOT DECLARED` |
| Final Architectural Closure | `NOT DECLARED` |

14.1 Open preconditions before final SG-3 approval/execution are:

1. supply or confirm the Stage 1 inventory and exact A-04/A-05 paths, including the portal summary-card mapping and the `controllers/portal.py` fingerprint reference;
2. reconcile all inherited regression references and counts, including the historical `401`/`61` wording versus the corrected R7 raw security evidence, without rewriting history;
3. supply the actual N-22/N-23 test implementations, detailed group mapping, exact run commands, and raw-output paths;
4. declare exact SG-3 output/capture paths or bounded patterns in N-08 before creation and obtain the required Owner/Executive Manager directive;
5. authorize any required company identity/branding asset source explicitly; no logo, contact source, or other asset is assumed; and
6. complete Architect final text/file-boundary review, Owner signature of the matching version, SHA-256 recording, preservation of the signed copy, and a specific Executive Manager SG-3 directive.

14.2 Gate closure requires the authorized execution, complete raw evidence, independent audit, and formal acceptance after those preconditions. This draft neither issues nor implies an SG-3 execution directive.

## Required attachments and cross-references

The final Executive Manager package must attach or expressly cross-reference the following; none is represented as complete in this draft:

| Required attachment | Draft location / remaining action |
|---|---|
| Feature ID / Disclosure ID / Acceptance Criteria mapping | Section 7 maps V3-AC-06 to V3-AC-14; Feature/Disclosure IDs were not supplied and must be mapped from governing records without invention |
| Execution, test and evidence file inventory | Sections 6, 9 and 11; Stage 1 inventory and final inventory remain required |
| Actual tests and run commands | Section 9; commands and detailed test inventory remain **BLOCKED** |
| Arabic and English PDF standard | Sections 3 and 8; final approved standard must be attached or linked |
| Desktop and mobile Portal standard | Sections 3 and 8; final approved standard must be attached or linked |
| Live Odoo test plan | Sections 10 and 11; execution remains separately authorized |
| Risk and dependency register | Section 14.1 open preconditions |
| Commercial/internal delivery separation | Sections 11.4–11.5 and 13.4 |
| Fingerprint preservation plan | Sections 5, 6, 11 and 13 |
| Explicit statement of what will not change | Sections 4, 5 and 13; no excluded function or historical record is changed |
