# R10 draft consistency audit — R9 to R10 draft

Baseline: `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` — Owner-signed R9
Draft audited: `CONTRACT-V3-COMMERCIAL-UX-001-R10-DRAFT.md`
Architectural decision SHA-256: `3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64`

## Conclusion

At the textual mapping level, every explicit file and artefact requirement in R9 has a mapping in the R10 draft. **No requirement is unmapped.** This is not evidence acceptance or execution authorization. The conditions and pre-existing-output ratification requirements below remain open and are disclosed rather than treated as accepted evidence.

All nine V3 test groups now have a Section 3.3 row: G1/N-21, G2/N-22, G3/N-23, G4/N-04, G5/N-05, G6/N-06, G7/N-24, G8/N-07, and G9/N-25. The minimum 68-test requirement and all acceptance criteria remain unchanged.

## Mapping table

| Requirement / artefact | R9 reference | R10 mapping | Status and conditions |
|---|---|---|---|
| `__manifest__.py` | §3.2 | A-01 | Mapped; existing boundary unchanged |
| `models/__init__.py` | §3.2 | A-02 | Mapped; append-only import only |
| `tests/__init__.py` | §3.2 | A-03 | Mapped; append-only imports only, including N-22–N-25 |
| QWeb report templates `report_balance_confirmation` and `report_balance_ar` | §3.2 | A-04 | Mapped by reference; exact paths remain in the Stage 1 inventory and are UNVERIFIED until that inventory is ratified |
| Portal summary-card template | §3.2 | A-05 | Mapped by reference; exact path remains in the Stage 1 inventory and is UNVERIFIED until that inventory is ratified |
| `static/description/index.html` | §3.2 | A-06 | Mapped; deferred SG-2 boundary unchanged |
| CSS, images, fonts, and bilingual content under `static/description/` | §3.2 | A-07 | Mapped as a category; exact new paths still require declaration |
| New original icons and images under `static/description/` | §3.3 | N-10 | Mapped; no manifest data registration and no real customer/competitor assets |
| Report/portal styling without a separate stylesheet | §3.2 | A-08 | Mapped; creates no file |
| `models/res_partner.py` | §3.3 | N-01 | Mapped |
| `views/res_partner_v3_views.xml` | §3.3 | N-02 | Mapped |
| `views/balance_confirmation_menu_v3.xml` | §3.3 | N-03 | Mapped |
| G4 `tests/test_v3_partner_action.py` | §3.3 | N-04 | Mapped |
| G5 `tests/test_v3_partner_fields.py` | §3.3 | N-05 | Mapped |
| G6 `tests/test_v3_menus_permissions.py` | §3.3 | N-06 | Mapped |
| G8 `tests/test_v3_security.py` | §3.3 | N-07 | Mapped |
| G1 `tests/test_g1_storefront_foundation.py` | §3.3 | N-21 | Mapped |
| G2 `tests/test_v3_pdf_render.py` | §9.2 and approved R10 decision | N-22 | Mapped; A-03 import, Required fingerprint, 8 tests |
| G3 `tests/test_v3_portal_ux.py` | §9.2 and approved R10 decision | N-23 | Mapped; A-03 import, Required fingerprint, 6 tests |
| G7 `tests/test_v3_documentation.py` | §9.2 and approved R10 decision | N-24 | Mapped; A-03 import, Required fingerprint, 6 tests |
| G9 `tests/test_v3_packaging.py` | §9.2 and approved R10 decision | N-25 | Mapped; A-03 import, Required fingerprint, 6 tests |
| `docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md` | §3.3 | N-08 | Mapped; required pre-creation declarations and gate records remain mandatory |
| `docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md` | §3.3 and §12.3 | N-09 | Mapped; internal evidence bundle only |
| D-01–D-09 commercial documents | §2.4.1 and §3.3 | N-11–N-19 | Mapped at the exact declared paths |
| `docs/screenshots/capture-register.md` — D-10 | §2.4.1 and §3.3 | N-20 | Mapped; capture metadata and SHA-256 remain mandatory |
| V3 archive, new RELEASE_MANIFEST, and package SHA256SUMS | §3.4 and §13.3 | §3.4; exact paths in Stage 1 inventory | Mapped by rule; paths and integrity remain subject to inventory ratification |
| Captures C-01–C-10 and delivery copies | §3.4.1 and §12 | N-20 register, §3.4.1, and §3.3.2 | Mapped conditionally; exact paths/patterns, provenance, gate approval, and hashes are required |
| Stage 1 inventory, including A-04/A-05 paths | §3.5 | §3.3.2 as ruled by the R10 decision | Covered only with exact paths/patterns in N-08 and all §3.3.2 conditions; pre-existing inventory requires explicit ratification |
| Menu state register | §3.5.1 | §3.3.2 as ruled | Covered after its exact path is declared; pre-existing output requires ratification |
| §1.6 conflict statement | §1.6 | §3.3.2 as ruled | Covered after its exact path is declared; pre-existing output requires ratification |
| Raw test logs and run evidence | §9.2.3 and §9.3 | §3.3.2 and N-09 bundle | Covered conditionally; run directory and evidence paths must be declared before generation |
| Installation log, version read-out, and smoke checklist | §10.1.6 and §12.3 | §3.3.2 and/or N-09 bundle | Covered conditionally; a standalone file needs a declared path |
| Upgrade evidence and before/after tables | §10.2.7 and §12.3 | §3.3.2 and/or N-09 bundle | Covered conditionally; a standalone file needs a declared path |
| Gate records and reports | §10.3 and §10.3.4 | N-08 acceptance record and §3.3.2 | Covered conditionally; this draft records no gate acceptance |
| Frozen-register comparison | SG-1 exit and §12.3 | N-09 bundle; §3.3.2 for any standalone file | Mapped inside the bundle; standalone paths require declaration |
| Permission and multi-company matrices | SG-4 exit and §9.3 | Raw test evidence, N-09 bundle, and §3.3.2 | Covered conditionally; no SG-4 opening is authorized |
| Claims, disclosure, open-item, and NOT DECLARED tables | §11 and §12.3 | N-09 bundle sections | Mapped inside the bundle; no separate file is required |
| Asset origin statements and licence records | §5.10 | N-20 for licence records; §3.3.2 for standalone evidence | Standalone origin statements require declared paths and provenance |
| Independent audit report CL-09 | §14.2 and §14.3 | §3.3.2 as audit output | Covered conditionally; exact path, internal-channel handling, and acceptance remain required |
| Commercial delivery package | §12.3.2 and §14.1 | §3.3.2 as delivery evidence | Covered conditionally; internal audit/governance exclusions remain, and no commercial release is authorized |
| V2 archive, V2 manifests/checksums/captures, LICENSE, PROJECT_LIVE_STATE.md, and frozen source/security/cron/controller files | §4.2 and §13.6 | Protected by existing prohibitions | No modification, deletion, rebuild, or replacement is authorized |
| Approved contracts in `docs/execute/` | §4.2 | Existing prohibition; R9 file unchanged | The R10 draft is a review artefact, not a second authorized contract |

## Disclosed open conditions

1. R10 is a draft pending Executive Manager issuance, Architect verification of the exact final text, Owner signature, and canonical/delivered-file SHA-256 recording. R9 remains the sole authorized revision.
2. Section 3.3.2 does not retrospectively authorize files created before R10. Existing SG-1/SG-2 outputs require an N-08 inventory of exact paths, origin, purpose, and integrity, plus explicit Architect and Owner ratification before being relied upon as accepted evidence.
3. Stage 1 inventory, menu state register, conflict statement, raw logs, install/upgrade artefacts, gate reports, independent audit output, commercial package, and captures must satisfy every §3.3.2 condition, including an expressly declared output directory and pre-creation N-08 path or bounded path-pattern declaration.
4. A-04/A-05 exact template paths remain UNVERIFIED until the Stage 1 inventory is ratified. No output-path declaration independently authorizes implementation, execution, gate acceptance, phase closure, product acceptance, or commercial release.
5. No SG-3 execution directive was issued. Product Acceptance, Phase Closure, Commercial Release Readiness, and Final Architectural Closure remain NOT DECLARED.
