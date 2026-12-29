# SG-3 UX-2 PDF & Portal — Read-Only Discovery and Contract Audit

**Status:** DRAFT AUDIT — READ-ONLY DISCOVERY ONLY; NOT AN EXECUTION DIRECTIVE
**Project:** `account_balance_confirmation`
**Target version:** `18.0.3.0.0`
**Historical contract:** R10, preserved unchanged
**Central decision:** `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001`
**Audit result:** SG-3 remains `BLOCKED` pending the approvals and evidence listed in Section 10

## 1. Scope and method

This audit inspected the repository files and the supplied ZIP archives without extracting or modifying them. It used read-only ZIP content access, SHA-256 computation, XML identifier inspection, and static class/method counting. No Odoo process, database, test suite, network request, service, capture, or source file was executed or changed.

The archive inspection is discovery evidence only. It is **not** an accepted Stage 1 inventory, an N-08 declaration, an Architect approval, an Owner signature, or an SG-3 authorization.

## 2. Source integrity

| Artefact | Bytes / entries | Verified SHA-256 |
|---|---:|---|
| `account_balance_confirmation-18.0.2.0.0.zip` | 1,768,291 bytes; 75 entries | `c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29` |
| `SG0_COMPLETE_EVIDENCE_R7.zip` | 80,366 bytes | `cb4819d084bc53064d7ca14ada67396ec2cb89e478f70578434e006487bc891f` |
| `R7_SUPPLEMENT_20261222.zip` | 89,814 bytes | `59138e7478f4a3f32dc4f4aea5c27365ba5aa5802ed71ed57d9e2a1701914a73` |
| `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` | 124,598 bytes | `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05` |
| Uploaded Arabic central decision source | 16,230 bytes; 241 lines | `ca8629ed7ab63811b6e12fa93107fb925d2bb96ceac051ab8d16c3cad49a30eb` |

The R10 canonical SHA-256 remains `4d1d8380d656905f268ebdc518fbb1367adf6589b2dee66bb926dc4c320464d2`. No R10, R9, R8, R7, V2 archive, historical log, or PR #7 file was modified by this audit.

## 3. File and template discovery

The following are exact paths inside the V2 archive. They are labelled as **archive inspection candidates**, not approved A-04/A-05 paths. Stage 1 inventory confirmation remains mandatory.

| Archive path | XML IDs / role | Bytes | SHA-256 | Discovery status |
|---|---|---:|---|---|
| `account_balance_confirmation/report/account_balance_confirmation_report.xml` | `report_balance_confirmation`; English report | 8,909 | `0cfbb23b3892fa5ef5ff7494608ee930def1506bc724943bab3f3df44cd38aec` | Candidate only; registered in V2 manifest `data` |
| `account_balance_confirmation/report/account_balance_confirmation_report_ar.xml` | `report_balance_ar`; Arabic report | 12,549 | `5fe31875cf23ed50a84f6392e535a54d0094eb6f769a77e2a58440f1bf03c064` | Candidate only; registered in V2 manifest `data` |
| `account_balance_confirmation/portal/templates/portal_confirmation.xml` | `portal_confirmation_page`, `portal_signature_fields`; confirmation page | 16,318 | `129cdfcc383bb51fc8d45f5210ef2511797aa5f6ff8ce662fab5c05e75a4e1f4` | Candidate only; registered in V2 manifest `data` |
| `account_balance_confirmation/portal/templates/portal_home.xml` | `portal_my_home_balance_confirmation`, `portal_balance_confirmation_breadcrumbs`, `portal_my_balance_confirmations`; portal home card | 2,759 | `a21a9cfa21edd5ade013209dc7db920c4deabff0a0318dfb08887e0e8559a17c` | Candidate only; registered in V2 manifest `data` |
| `account_balance_confirmation/controllers/portal.py` | Portal controller reference | 13,780 | `fa6a45e2f44b21c3e916e42816a1b376724ba8eebe90d7bb2e2a387ebacb2d37` | Read-only fingerprint candidate; no modification authorized |
| `account_balance_confirmation/tests/__init__.py` | Prior test registration | 381 | `752f3f60282a4b83cb4a57885a99eaba8c63303e98f9803d83a7617b44f1a038` | Read-only fingerprint candidate; A-03 remains additive-only |
| `account_balance_confirmation/security/ir.model.access.csv` | Security baseline | 3,628 | `631a1137f25abfea838f6d19928c669614bbf3187769c6a0279bc927c78fe86f` | Read-only fingerprint candidate; no security modification authorized |

The V2 manifest registers both portal XML files in `data`. That fact proves their presence and registration only. It does not prove that both are within the singular A-05 summary-card boundary or that either may be edited.

## 4. Owner direction concerning A-05

The Owner requests visual harmony for both the portal-home confirmations card and the confirmation-page summary card, conditional on inspection and Architect review confirming a visual-only change within the Frozen Core boundary.

This audit records that request as a **proposed scope question**, not as approval:

- `portal_home.xml` contains the portal-home card identifiers listed above.
- `portal_confirmation.xml` contains the confirmation page and signature-field identifiers listed above.
- R10 A-05 currently refers to the portal summary-card template and requires Stage 1 enumeration.
- The Architect must decide whether A-05 includes one file, the other file, or both, and must confirm that no route, token field, permission statement, data contract, or Frozen Core behavior changes.

Until that decision and the accepted Stage 1 inventory exist, A-05 and any portal-home edit remain `BLOCKED`.

## 5. Static prior-test inventory

The V2 archive contains these 14 prior test modules. Counts below are static counts of `def test_...` methods in the archived source; they are not new test results.

| Archive test path | Static methods |
|---|---:|
| `account_balance_confirmation/tests/test_arabic_amount_to_words.py` | 13 |
| `account_balance_confirmation/tests/test_arabic_rtl_pdf.py` | 28 |
| `account_balance_confirmation/tests/test_balance_as_of.py` | 16 |
| `account_balance_confirmation/tests/test_bilingual_email.py` | 21 |
| `account_balance_confirmation/tests/test_hardening.py` | 13 |
| `account_balance_confirmation/tests/test_identity_hardening.py` | 19 |
| `account_balance_confirmation/tests/test_language_resolution.py` | 8 |
| `account_balance_confirmation/tests/test_p3_scheduling_cron.py` | 15 |
| `account_balance_confirmation/tests/test_p4_packaging.py` | 8 |
| `account_balance_confirmation/tests/test_p4_partner_integration.py` | 17 |
| `account_balance_confirmation/tests/test_pdf_access.py` | 11 |
| `account_balance_confirmation/tests/test_portal_ux.py` | 8 |
| `account_balance_confirmation/tests/test_portal_workflow.py` | 18 |
| `account_balance_confirmation/tests/test_security_sod.py` | 10 |
| **Total static methods** | **205** |

The R10 contractual new-test rows remain `tests/test_v3_pdf_render.py` (N-22, G2, V3-T-PDF-01 to V3-T-PDF-08) and `tests/test_v3_portal_ux.py` (N-23, G3, V3-T-PTL-01 to V3-T-PTL-06). Those files are not present in the V2 archive, and their existence or passing status is not inferred.

## 6. Raw historical regression evidence

The following values were recomputed from the raw files in `SG0_COMPLETE_EVIDENCE_R7.zip`. They are historical SG-0/SG-1 evidence, not SG-3 execution evidence.

| Raw log | Bytes | SHA-256 | Runner summary / unique count | `SKIP:` events |
|---|---:|---|---|---:|
| `SG0_COMPLETE_EVIDENCE_R7/R5_V1_95.log` | 148,218 | `8147bdd59f3e000060af96433b42cd053420978a1a78cf829cced34a71f1cec3` | 0 failed, 0 error(s) of 95 tests | 0 |
| `SG0_COMPLETE_EVIDENCE_R7/R6_RUN_20261220_143029/r6_Full_205.log` | 210,612 | `57e10b6ea73df887c000d9c3b8f786d63eec9bc30ba2d2de93d2388b02a50bd3` | 0 failed, 0 error(s) of 205 tests | 0 |
| `SG0_COMPLETE_EVIDENCE_R7/R6_RUN_20261220_143029/r6_P3_15.log` | 31,430 | `3029fcc15c3237e9a4ccc3dbeb67d994a0cee756827ecafe1addf134246f05b6` | 0 failed, 0 error(s) of 15 tests | 0 |
| `SG0_COMPLETE_EVIDENCE_R7/R6_RUN_20261220_143029/r6_P4_25.log` | 16,552 | `2a11c82c889912dd76879dce55776ab1a5bc765d0503e2c4033e92f2b2554ef4` | 0 failed, 0 error(s) of 25 tests | 0 |
| `SG0_COMPLETE_EVIDENCE_R7/R6_RUN_20261220_143029/r6_Security_61.log` | 63,803 | `f33605e060ac5d8b9b761ddf99d7ae439bba06c05dca05d2d804bfc74c637dfe` | 40 unique class/method tests in five classes; 0 failed, 0 error(s) | 0 |

The Security classes are `TestD01Model`, `TestD01Portal`, `TestG13Security`, `TestPdfAccessModel`, and `TestPdfAccessPortal`. The class/method regex used was `: Starting ([A-Za-z_][A-Za-z0-9_]*)\.([A-Za-z_][A-Za-z0-9_]*)`.

The corrected current reporting matrix for draft review is therefore: V1 `95`, Full `205`, P3 `15`, P4 `25`, Security `40`. These reporting groups may overlap; their arithmetic sum is **not** an independent-test total. Historical R10 wording containing `61` and `401` is preserved as history and must not be used as the current SG-3 count without the formal correction/adoption review.

Raw-evidence caveat: `R6_RUN_RESULTS.txt` records SQL `ERROR` duplicate-key lines in the Full and P4 logs even though their runner summaries state `0 failed, 0 error(s)`. Those historical logs require explicit adjudication; this audit does not convert them into SG-3 PASS evidence. Under current `AGENTS-V2-1.md` Chapter 16 Article 3.1, zero `SKIP:` events plus the verified Odoo 18 runner summary is the applicable zero-skip adjudication; it does not erase the SQL caveat.

## 7. Commands, N-08, and output declarations

- Exact SG-3 run commands are **not established**. N-22/N-23 are contractual rows, not proof of implemented tests or an executable environment.
- Historical R6 command artefacts are SG-0-only, are not SG-3 authorization, and contain credential material; they are not reproduced in this audit or in the SG-3 draft.
- R10 declares the N-08 path `docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md`, the internal bundle path `docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md`, and the capture register path `docs/screenshots/capture-register.md`.
- No accepted N-08 file or exact SG-3 output/capture path pattern was found in the available repository or archives. Exact SG-3 paths or bounded patterns must be declared in N-08 before creation and approved by Owner and Executive Manager under R10 Section 3.3.2.
- C-03, C-04, and C-05 remain required capture classes from R10 Section 12.2; no capture filename is invented.

## 8. Feature, Disclosure, and Acceptance mapping

- V3-AC-06 through V3-AC-14 and their R10 test mappings are retained in the SG-3 draft, subject to the express corrections identified in this audit.
- A complete Feature ID mapping was not supplied in the available central decision or R10 text. It remains `UNVERIFIED`; no Feature ID is invented.
- R10 Section 11.1 preserves the disclosure records `LIM-A`, `L-2 / IDR-11`, `L-3`, `L-5`, and `BAC/00120` to `BAC/00122`. They remain historical/internal disclosure records and are not rewritten or represented as resolved by this UX-2 draft.
- R10 Section 11.2 requires claim-to-feature traceability for commercial claims. The final SG-3 attachment must populate the mapping from governing records before approval; SG-3 does not authorize commercial-document changes.

## 9. Company identity and assets

The Owner directs use of standard company data already in the system and prohibits assumed external assets. Read-only repository and archive inspection cannot verify live Odoo company data or declare an authorized local logo/contact asset.

Accordingly, the final contract must require an authorized read-only discovery of the existing company data source or a local asset expressly declared in the accepted Stage 1 inventory or N-08. No external asset, network resource, new field, or new data source is assumed. If no authorized source is confirmed, the affected PDF requirement remains `BLOCKED`.

## 10. Required dispositions before final SG-3 approval

1. The Architect must decide the A-05 file boundary, including whether `portal_confirmation.xml`, `portal_home.xml`, or both are visual-only in scope, after accepted Stage 1 inventory confirmation.
2. The Executive Manager must issue the final central architectural decision; the Owner's approval of the structural reference is not represented here as Executive Manager issuance.
3. The accepted Stage 1 inventory and N-08 declarations must supply the exact A-04/A-05 paths, controller fingerprint reference, output paths, and capture path patterns.
4. The corrected Security 40/overlapping-group matrix and the historical SQL caveat require explicit architectural/Owner adjudication; no historical text is silently rewritten.
5. Actual N-22/N-23 implementations, detailed test mapping, and exact SG-3 commands must be supplied and recorded before execution.
6. The authorized company identity/asset source must be confirmed without external assumptions.
7. The final contract requires Architect final text/file-boundary review, Owner signature of the matching version, SHA-256 recording and preservation, and a specific Executive Manager SG-3 directive.

## 11. Non-authorization statement

This audit does not issue or imply an SG-3 execution directive. It does not declare Product Acceptance, Phase Closure, Commercial Release Readiness, Final Architectural Closure, or final SG-2 acceptance. SG-4 remains `NOT OPEN`; SG-2 remains `INCOMPLETE — FINAL ACCEPTANCE DEFERRED`; SG-1 remains `CLOSED — ACCEPTED`.
