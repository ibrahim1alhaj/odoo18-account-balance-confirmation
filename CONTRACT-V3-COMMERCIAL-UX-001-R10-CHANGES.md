# R10 draft change list — R9 to R10 draft

Baseline: `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` — Owner-signed R9
Baseline delivered-file SHA-256: `e3429d0a57d4f98a56b80a904eab5985b0e4d5c720d2df4d1978e21cf5e99fe5`
Architectural decision: supplied R10 architectural decision
Decision-file SHA-256: `3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64`
Output: `CONTRACT-V3-COMMERCIAL-UX-001-R10-DRAFT.md`
Status: DRAFT FOR ARCHITECT REVIEW — PENDING ISSUANCE — NOT OWNER-SIGNED
Execution: NOT AUTHORIZED

## Affirmation

Every substantive change is confined to the four approved test-file rows, the approved alternative Section 3.3.2, and formal R10 draft version/status records. No acceptance criterion, scope, gate order, Feature ID, Disclosure ID, test definition, frozen component, historical evidence file, or prior authorized revision was changed; prior R9 status is preserved in Section 0 and in the unchanged R9 file. The Owner-signed R9 file remains unchanged and remains the sole authorized contract revision while this draft is pending.

## Changes

### 1. Header / version

- **Old text:**
```text
R9 — OWNER-SIGNED — 2026-12-26 — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING INDEPENDENT EXECUTION DIRECTIVE
```
- **New text:**
```text
R10 — DRAFT FOR ARCHITECT REVIEW — PENDING EXECUTIVE MANAGER ISSUANCE AND OWNER SIGNATURE — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING INDEPENDENT EXECUTION DIRECTIVE
```

### 2. Section 0 / Revision

- **Old text:** `R9 — OWNER-SIGNED — 2026-12-26`
- **New text:** `R10 — DRAFT — PENDING ISSUANCE — NOT OWNER-SIGNED`

### 3. Section 0 / R10 draft revision record

Inserted before `Document status`, without changing the R9 revision record:

```text
R10 draft revision record
R10 — DRAFT — PENDING EXECUTIVE MANAGER ISSUANCE, ARCHITECT VERIFICATION OF THE EXACT FINAL TEXT, OWNER SIGNATURE, AND CANONICAL/DELIVERED-FILE SHA-256 RECORDING — implements the supplied R10 architectural decision, SHA-256 3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64, by adding N-22 to N-25 and the approved alternative Section 3.3.2 only, plus formal version/status lines. R9 remains the sole authorized contract revision and is preserved unchanged. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. This draft does not authorize implementation, execution, gate acceptance, phase closure, product acceptance, or commercial release.
```

### 4. Section 3.3 / N-22 to N-25

Inserted after N-21 and before Section 3.3.1:

```text
N-22
tests/test_v3_pdf_render.py
Group G2
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G2, 8 tests — V3-T-PDF-01 to V3-T-PDF-08; covers V3-AC-06 to V3-AC-10
Required
N-23
tests/test_v3_portal_ux.py
Group G3
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G3, 6 tests — V3-T-PTL-01 to V3-T-PTL-06; covers V3-AC-11 to V3-AC-14
Required
N-24
tests/test_v3_documentation.py
Group G7
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G7, 6 tests — V3-T-DOC-01 to V3-T-DOC-06; covers V3-AC-24 to V3-AC-27
Required
N-25
tests/test_v3_packaging.py
Group G9
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G9, 6 tests — V3-T-PKG-01 to V3-T-PKG-06; covers V3-AC-33 to V3-AC-36
Required
```

### 5. Section 3.3.2 / approved alternative text

Inserted after Section 3.3.1 and before Section 3.4. The decision delimiter `END OF R10 §3.3.2` was not included as contract text.

```text
3.3.2 Output and Evidence Files — Controlled Path-Based Exception
Notwithstanding Section 3.1, evidence files, screenshots, captures, execution logs, audit reports, installation and upgrade artefacts, gate outputs, verification records, and delivery evidence created under an expressly declared contractual output directory do not require individual source-file or test-file rows in Section 3.3 solely because of their filenames.
This exception applies only where all of the following conditions are satisfied:
1. The applicable output directory is expressly declared in the governing contract.
2. The exact expected file paths, or an expressly bounded and unambiguous path pattern, are declared in change set N-08 before the files are created.
3. The applicable gate directive is approved by both the Owner and the Executive Manager before output generation.
4. Each generated file is included in the applicable evidence inventory and integrity manifest.
5. Required SHA-256 fingerprints, provenance, and verification records are preserved.
6. The output remains within the declared directory and authorized gate scope.
This exception does not apply to application source code, test definitions, test registration files, frozen components, contractual baselines, or any file that changes application behaviour or acceptance criteria. Such files remain exclusively governed by the exhaustive rows and change-control requirements of Sections 3.2 and 3.3.
Files created before this revision shall not receive automatic retrospective authorization. Their exact paths, origin, purpose, and integrity shall be inventoried in N-08 and submitted for explicit architectural and Owner ratification before they are relied upon as contractually accepted evidence.
No output-path declaration or evidence-file exception shall independently authorize implementation, execution, gate acceptance, phase closure, or commercial release.
```

### 6. Section 10.3.6 / formal draft gate status

- **Old text:** R9 gate status, including the R9 Owner-signature statement.
- **New text:** R10 draft gate status, with SG-3 pending R10 effective authorization and an independent execution directive; no SG-3 directive is issued.

### 7. Section 14.4.1 / formal draft status

- **Old text:** R9 issuance/signature status.
- **New text:** R10 pending issuance, Architect verification of the exact final text, Owner signature, and hash recording; R9 remains the sole authorized revision; no SG-3 execution is authorized by this draft.

## Verification

- The inserted Section 3.3.2 text matches the approved alternative decision text after line-ending normalization.
- Reverse application of every listed operation reproduced the exact R9 bytes.
- Identifier preservation passed; the only added row identifiers are N-22, N-23, N-24, and N-25.
- BOM and CRLF were preserved in the R10 draft; there are no bare LF line endings.
- The Owner-signed R9 authorized file remains unchanged at SHA-256 `e3429d0a57d4f98a56b80a904eab5985b0e4d5c720d2df4d1978e21cf5e99fe5`.
- No SG-3 execution directive was issued and SG-3 was not opened.

## Draft hashes

These hashes identify the draft only; they are not Owner-signed legal authorization hashes.

- Delivered-file SHA-256 (BOM and CRLF preserved): `ff0d8931a4911260b2768927c9140e193cac2c8af5745ee336fcec808f07e1ac`
- Canonical SHA-256 (UTF-8, LF, no BOM): `a52b81ee7765f4755e9483723bd2e2c7099c982fd56567730c8c41f8a57be503`
- Delivered-file size: `122703` bytes; line count: `1435`.
