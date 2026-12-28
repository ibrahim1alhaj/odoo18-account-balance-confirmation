# R11 draft change list — R10 to R11 draft

Baseline: `CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md` — Owner-signed R10
Baseline delivered-file SHA-256: `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05`
Output: `CONTRACT-V3-COMMERCIAL-UX-001-R11-DRAFT.md`
Status: DRAFT FOR ARCHITECT REVIEW — PENDING ISSUANCE — NOT OWNER-SIGNED
Execution: NOT AUTHORIZED; no SG-3 directive is issued

## Affirmation

This draft implements the requested one-shot full-contract audit and UX-2 visual specification. Existing identifiers are preserved; no new acceptance criterion ID is introduced. Historical revision records are not rewritten; current-status precedence and Section 9.1.6 expressly supersede inherited numeric references for current gates. R10 remains the sole authorized revision while this draft is pending.

## Changes

### 1. Header / R11 draft status

- **Occurrences:** 1

- **Old text:**
```text
R10 — OWNER-SIGNED — 2026-12-27 — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING INDEPENDENT EXECUTION DIRECTIVE
```

- **New text:**
```text
R11 — DRAFT FOR ARCHITECT REVIEW — PENDING EXECUTIVE MANAGER ISSUANCE AND OWNER SIGNATURE — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE
```

### 2. Header / draft date metadata

- **Occurrences:** 1

- **Old text:**
```text
Date of draft: 2026-12-15
```

- **New text:**
```text
Date of draft: PENDING — R11 DRAFT
```

### 3. Header / issued revision metadata

- **Occurrences:** 1

- **Old text:**
```text
Revision issued: R5 — 2026-12-17 — OWNER-SIGNED on 2026-12-17
```

- **New text:**
```text
Revision issued: R10 — OWNER-SIGNED on 2026-12-27; R11 is a draft pending issuance
```

### 4. Header / final authorized revision metadata

- **Occurrences:** 1

- **Old text:**
```text
Final authorized revision: R6 — 2026-12-19 — OWNER-SIGNED on 2026-12-19; R5 remains the prior Owner-signed revision
```

- **New text:**
```text
Final authorized revision: R10 — OWNER-SIGNED on 2026-12-27; R11 is not authorized
```

### 5. Header / final authorized date metadata

- **Occurrences:** 1

- **Old text:**
```text
Date of final authorized revision: 2026-12-19
```

- **New text:**
```text
Date of final authorized revision: 2026-12-27
```

### 6. Section 0 / Revision

- **Occurrences:** 1

- **Old text:**
```text
Revision
R10 — OWNER-SIGNED — 2026-12-27
Prior revision history
```

- **New text:**
```text
Revision
R11 — DRAFT — PENDING ISSUANCE — NOT OWNER-SIGNED
Prior revision history
```

### 7. Section 0 / R11 draft record and current-status precedence

- **Occurrences:** 1

- **Old text:**
```text

Document status
```

- **New text:**
```text

R11 draft revision record
R11 — DRAFT — PENDING EXECUTIVE MANAGER ISSUANCE, ARCHITECT REVIEW OF THE EXACT FINAL TEXT, OWNER SIGNATURE, AND CANONICAL/DELIVERED-FILE SHA-256 RECORDING — implements the requested full-contract audit, corrected prior-regression reporting matrix, current-status references, and measurable UX-2 visual specification. R10 remains the sole authorized contract revision and is preserved unchanged. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE. This draft does not authorize implementation, execution, gate acceptance, phase closure, product acceptance, or commercial release.
Current status precedence
Historical revision records and SG-0-only authorization or gate-status text are preserved for history and do not open or close a current gate. Current gate status is stated in Sections 10.3.6 and 14.4.1; Product Acceptance, Phase Closure, Commercial Release Readiness, and Final Architectural Closure remain NOT DECLARED.
Document status
```

### 8. Section 2.2.9 / measurable UX-2 visual specification

- **Occurrences:** 1

- **Old text:**
```text
2.3 UX-3 — Accountant Experience (priority P3)
```

- **New text:**
```text
2.2.9 UX-2 measurable visual specification. The following requirements elaborate V3-AC-06 to V3-AC-14 and do not change any field meaning, data contract, accounting result, matching or objection logic, token verification, portal permission, controller, or amount_in_words implementation. No new acceptance criterion ID is introduced.
2.2.9.1 PDF page frame. Each PDF page is A4 portrait and carries one repeated header with the company logo and existing company identity, and one repeated footer with existing company contact details and page number n / total. The logo and contact details must come from existing company data or local assets already declared in the accepted Stage 1 inventory or N-08; no new asset, network resource, field, or data source is authorized. If no authorized source exists, SG-3 is BLOCKED.
2.2.9.2 PDF separation and frozen balance. The customer/partner data and confirmation block is visually separate from the company approval block. It contains a formatted partner data table and a prominent frozen-balance box showing the numeric amount, currency, and amount_in_words. The produced amount_in_words string remains character-for-character identical to V2.
2.2.9.3 PDF signature and stamp grid. The bottom of the customer/confirmation block is a balanced two-column grid with equal available width: one column contains signatory data and signature, and the other contains a labelled Company Stamp box with a fixed height. The stamp box has identical fixed height in English and Arabic, with no clipped or overflowing content.
2.2.9.4 PDF company approval. The company approval block is independent and framed. Its result banner is directly above the signature area and contains two clearly labelled text and visual checkboxes: Matching / مطابق and Not Matching / غير مطابق; exactly one is selected, and colour is never the only indicator. Administrative signature fields are presented in a divided table, not as floating text.
2.2.9.5 PDF direction and evidence. Arabic mirrors direction, margins, and column order completely relative to English. V3-T-PDF-06 proves the text value, V3-T-PDF-07 the visual layout, and V3-T-PDF-08 the amount and currency. No full Access Token appears in any PDF or capture.
2.2.9.6 Portal hierarchy. The portal summary card presents amount, currency, confirmation date, and request state with a clear visual hierarchy and readable badges, without adding or removing fields or changing the data contract. V3-T-PTL-01 and V3-T-PTL-05 and V3-T-PTL-06 verify the presentation.
2.2.9.7 Portal responsiveness and targets. The card has no horizontal overflow at 360, 768, 1024, and 1440 CSS pixels in both languages; every interactive target is at least 44 by 44 CSS pixels; text remains readable and no element overlaps at any of the four widths. V3-T-PTL-05 and V3-T-PTL-06 verify these requirements.
2.2.9.8 Live visual evidence. C-03, C-04, and C-05 must be captured from the running module in live Odoo after the update, using only paths or patterns declared in N-08 under Section 3.3.2. Dry text-only or visually unbalanced output is rejected. Each capture follows Section 12.1 and is registered with path, screen, language, viewport width, module version, date, and SHA-256.
2.3 UX-3 — Accountant Experience (priority P3)
```

### 9. V3-AC-06 / PDF page frame and direction

- **Occurrences:** 1

- **Old text:**
```text
The English PDF renders LTR and the Arabic PDF renders RTL with mirrored margins and mirrored column order. Both existing QWeb templates report_balance_confirmation and report_balance_ar are retained with their identifiers and current report actions, their appearance only is updated, and both share one data contract with no change to fields, values or template-selection logic. Direction is driven by the document language only
V3-T-PDF-01, V3-T-PDF-02
```

- **New text:**
```text
The English PDF renders LTR and the Arabic PDF renders RTL with mirrored margins and mirrored column order. Both existing QWeb templates report_balance_confirmation and report_balance_ar are retained with their identifiers and current report actions, their appearance only is updated, and both share one data contract with no change to fields, values or template-selection logic. Direction is driven by the document language only. The A4 page frame, repeated company header, and repeated contact/page-number footer of Section 2.2.9 are present in both languages
V3-T-PDF-01, V3-T-PDF-02, V3-T-PDF-07
```

### 10. V3-AC-07 / separated PDF blocks

- **Occurrences:** 1

- **Old text:**
```text
The customer data block and the company approval block are two distinct sections with no interleaved field, in both languages
```

- **New text:**
```text
The customer data block and the company approval block are two distinct framed sections with no interleaved field, in both languages, including the separated blocks and signature/stamp grid of Section 2.2.9
```

### 11. V3-AC-08 / result banner and corrected regression reference

- **Occurrences:** 1

- **Old text:**
```text
The result is stated as Matching or Not Matching in text plus a visual marker, and the matching suite result is unchanged from the baseline
V3-T-PDF-04, and the matching tests of the 401 set
```

- **New text:**
```text
The result is stated as Matching or Not Matching in text plus a visual marker, with the two labelled text and visual checkboxes of Section 2.2.9, and the matching suite result is unchanged from the baseline
V3-T-PDF-04, and the matching tests of the prior regression reporting set
```

### 12. V3-AC-09 / signature and stamp grid

- **Occurrences:** 1

- **Old text:**
```text
The signature box and the stamp box are present and labelled in both languages, and no full token appears anywhere in the PDF
```

- **New text:**
```text
The signature box and the stamp box are present and labelled in both languages with the fixed-height grid of Section 2.2.9, and no full token appears anywhere in the PDF
```

### 13. V3-AC-11 / portal hierarchy

- **Occurrences:** 1

- **Old text:**
```text
The portal summary card presents reference, date, currency, balance and state with unchanged field meanings; no field is added to or removed from the data contract
```

- **New text:**
```text
The portal summary card presents reference, date, currency, balance and state with unchanged field meanings, a clear visual hierarchy, and readable badges of Section 2.2.9; no field is added to or removed from the data contract
```

### 14. V3-AC-13 / corrected Security matrix

- **Occurrences:** 1

- **Old text:**
```text
Token verification and portal permissions are unchanged: the 61 security tests report 0 failed, 0 errors, 0 skipped
V3-T-PTL-04 and the security group of the 401 set
```

- **New text:**
```text
Token verification and portal permissions are unchanged: the 40 security tests report 0 failed, 0 errors, 0 skipped
V3-T-PTL-04 and the Security group of the prior regression reporting set
```

### 15. V3-AC-14 / portal breakpoints and targets

- **Occurrences:** 1

- **Old text:**
```text
The portal card has no horizontal overflow at 360, 768 and 1440 px, every interactive target is at least 44 by 44 px, and text is readable in both languages
```

- **New text:**
```text
The portal card has no horizontal overflow at 360, 768, 1024 and 1440 px, every interactive target is at least 44 by 44 px, and text is readable in both languages
```

### 16. V3-AC-28 / prior regression reporting groups

- **Occurrences:** 1

- **Old text:**
```text
The 401 prior tests run live and report 0 failed, 0 errors, 0 skipped at the baseline gate and at the final gate, with raw output delivered
the 401 set at SG-0 and SG-6
```

- **New text:**
```text
The prior regression reporting groups run live and report 0 failed, 0 errors, 0 skipped at the baseline gate and at the final gate, with raw output delivered
the prior regression reporting set at SG-0 and SG-6
```

### 17. Section 9.1 / corrected prior regression matrix

- **Occurrences:** 1

- **Old text:**
```text
9.1 The prior test baseline — 401 tests, mandatory
Set
Tests
Role in V3
V1
95
Mandatory at SG-0, SG-3, SG-4, SG-6
Full
205
Mandatory at SG-0, SG-3, SG-4, SG-6
P3
15
Mandatory at SG-0, SG-3, SG-4, SG-6
P4
25
Mandatory at SG-0, SG-3, SG-4, SG-6
Security
61
Mandatory at SG-0, SG-3, SG-4, SG-6
Total
401
—
```

- **New text:**
```text
9.1 The prior regression reporting groups — mandatory
Set
Tests
Role in V3
V1
95
Mandatory at SG-0, SG-3, SG-4, SG-6
Full
205
Mandatory at SG-0, SG-3, SG-4, SG-6
P3
15
Mandatory at SG-0, SG-3, SG-4, SG-6
P4
25
Mandatory at SG-0, SG-3, SG-4, SG-6
Security
40
Mandatory at SG-0, SG-3, SG-4, SG-6
Total
N/A
Overlapping reporting groups; no independent-test total is calculated or required (R7 Section 3)
The five groups above are referred to as the prior regression reporting set.
```

### 18. Section 9.1.2 / live prior groups

- **Occurrences:** 1

- **Old text:**
```text
Under this contract the 401 tests are executed live.
```

- **New text:**
```text
Under this contract the five prior regression reporting groups are executed live.
```

### 19. Section 9.1.4 / corrected Security count

- **Occurrences:** 1

- **Old text:**
```text
The five groups are re-run in full from the start on the unmodified V2 extraction: V1 (95), Full (205), P3 (15), P4 (25), Security (61).
```

- **New text:**
```text
The five groups are re-run in full from the start on the unmodified V2 extraction: V1 (95), Full (205), P3 (15), P4 (25), Security (40).
```

### 20. Section 9.1.6 / historical-reference precedence

- **Occurrences:** 1

- **Old text:**
```text
9.2 The new V3 test set — minimum 68 tests
```

- **New text:**
```text
9.1.6 Current matrix and historical references. The corrected matrix of R7 Section 3 is the operative baseline for current gates. Historical references to 61 Security tests or a 401-test run in prior revision records, including Sections 0.7–0.9, are retained only as history and are superseded for current gates by this Section 9.1. The groups overlap; no test is modified, removed, or counted twice, and no arithmetic sum is used as an independent-test total.
9.2 The new V3 test set — minimum 68 tests
```

### 21. Section 5.11 / report-specific specification

- **Occurrences:** 1

- **Old text:**
```text
5.11 Report-specific specification. A4 portrait. A repeated header block carrying the company identity once per page. A repeated footer carrying the page number as n / total. The customer data block before the company approval block. The result banner directly above the signature area. The signature area and the stamp area are two labelled boxes with fixed minimum height. No section break that orphans a table header from its first row.
```

- **New text:**
```text
5.11 Report-specific specification. A4 portrait and the measurable requirements of Section 2.2.9 are binding. A repeated header block carries the company identity and logo once per page; a repeated footer carries existing contact details and the page number as n / total. The customer data block is before the company approval block. The result banner is directly above the signature area. The signature area and stamp area are labelled boxes in the fixed-height grid of Section 2.2.9. No section break that orphans a table header from its first row.
```

### 22. Section 10.3 / SG-0 prior regression reference

- **Occurrences:** 1

- **Old text:**
```text
live 401 test run at 0/0/0, all five groups re-run in full per Section 9.1.4
```

- **New text:**
```text
live prior regression reporting set run at 0/0/0, all five groups re-run in full per Section 9.1.4
```

### 23. Section 10.3 / SG-3 entry revision reference

- **Occurrences:** 1

- **Old text:**
```text
SG-1 accepted and closed; R9 effective authorization; Owner approval of the revised gate sequence
```

- **New text:**
```text
SG-1 accepted and closed; R11 effective authorization; Owner approval of the revised gate sequence
```

### 24. Section 10.3 / SG-3 visual acceptance

- **Occurrences:** 1

- **Old text:**
```text
Redesigned report and portal card; group G2 and G3 tests at 0/0/0;
```

- **New text:**
```text
Redesigned report and portal card meeting Section 2.2.9; group G2 and G3 tests at 0/0/0;
```

### 25. Sections 10.3 / SG-3 and SG-4 prior regression references

- **Occurrences:** 2

- **Old text:**
```text
the 401 set rerun at 0/0/0
```

- **New text:**
```text
the prior regression reporting set rerun at 0/0/0
```

### 26. Section 10.3 / SG-6 prior regression reference

- **Occurrences:** 1

- **Old text:**
```text
The 401 set at 0/0/0; the full V3 set at 0/0/0
```

- **New text:**
```text
The prior regression reporting set at 0/0/0; the full V3 set at 0/0/0
```

### 27. Section 14.3 / CL-02 prior regression groups

- **Occurrences:** 1

- **Old text:**
```text
The 401 prior tests pass live at 0 failed, 0 errors, 0 skipped
```

- **New text:**
```text
The prior regression reporting groups pass live at 0 failed, 0 errors, 0 skipped
```

### 28. Section 10.3.6 / R11 draft gate status

- **Occurrences:** 1

- **Old text:**
```text
10.3.6 R10 gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING INDEPENDENT EXECUTION DIRECTIVE. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation. R10 is Owner-signed on 2026-12-27 under the supplied R10 architectural decision; no SG-3 execution directive is issued by this revision.
```

- **New text:**
```text
10.3.6 R11 draft gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation. R11 is a draft pending Executive Manager issuance, Architect review of the exact final text, Owner signature, and canonical and delivered-file SHA-256 recording; no SG-3 execution directive is issued by this draft. Historical revision and SG-0-only authorization records do not open or close a current gate.
```

### 29. Section 14.4.1 / R11 draft status

- **Occurrences:** 1

- **Old text:**
```text
14.4.1 R10 gate status is stated in Section 10.3.6. R10 was issued by the Executive Manager, approved by the Architect under the supplied R10 architectural decision, and signed by the Owner on 2026-12-27; its canonical and delivered-file SHA-256 values are computed and recorded. SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this revision.
```

- **New text:**
```text
14.4.1 R11 draft gate status is stated in Section 10.3.6. R11 remains pending Executive Manager issuance, Architect review of the exact final text, Owner signature, and canonical and delivered-file SHA-256 recording. R10 remains the sole authorized contract revision and its status is preserved in Section 0. SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this draft.
```

## Verification

- Reverse application of every operation reproduced the exact R10 bytes.
- Identifier preservation passed; no existing identifier was removed and no new identifier was introduced.
- BOM and CRLF were preserved in the R11 draft.
- Historical R6/R7/R8/R9/R10 records remain in the contract and Git history; current gates use the new precedence and corrected matrix.
- No SG-3 execution directive was issued and SG-3 was not opened.

## Draft hashes

These hashes identify the R11 draft only; they are not Owner-signed legal authorization hashes.
- Delivered-file SHA-256 (BOM and CRLF preserved): `13bd908e8de30a1060aa0ac8c342c9579fbee361bd05b3e302aedcb7edfc9164`
- Canonical SHA-256 (UTF-8, LF, no BOM): `9ee47eeb2ae5b5c1f9c4cbda525eb604152f455582419d8b9e0553c3fb61a684`
- Delivered-file size: `130656` bytes; line count: `1466`.
