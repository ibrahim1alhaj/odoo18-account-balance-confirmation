# Request for Architectural Decision — R11 (One-Shot Package)

Project: `account_balance_confirmation`
Governing contract: `CONTRACT-V3-COMMERCIAL-UX-001`
Baseline: R10 — Owner-signed 2026-12-27
Baseline delivered-file SHA-256: `e253450094b37f68bc6aa1138ec44c3f83f04dc03a5b0e5088177b23adcc7f05`
Requested output: one architectural decision covering the complete R11 draft, without partial approval or additional review rounds.

## 1. Problem and raw evidence

R10 contains inherited editorial and numeric references that can confuse future gates:

- Section 9.1 and V3-AC-13 refer to Security 61 and a 401-test set.
- V3-AC-08, V3-AC-28, Section 10.3, and Section 14.3 use the 401 set or 401 prior tests.
- Section 10.3 SG-3 entry still says `R9 effective authorization`.
- Header metadata still names R5/R6 as the issued/final authorized revision.
- Sections 0.7–0.9 and Section 14.4 contain historical SG-0-only authorizations and statuses that must not be rewritten, but must not open or close a current gate.

The corrected raw SG-0 evidence is `SG0_COMPLETE_EVIDENCE_R7.zip`, SHA-256 `cb4819d084bc53064d7ca14ada67396ec2cb89e478f70578434e006487bc891f`. Its `r6_Security_61.log`, SHA-256 `f33605e060ac5d8b9b761ddf99d7ae439bba06c05dca05d2d804bfc74c637dfe`, contains 40 unique class/method tests in five classes: `TestD01Model`, `TestD01Portal`, `TestG13Security`, `TestPdfAccessModel`, and `TestPdfAccessPortal`, with `0 failed`, `0 error(s)`, and zero `SKIP:` events. R7 Section 3 expressly says that the groups overlap and that their arithmetic sum is not an independent-test total.

The uploaded `p4-09-english-pdf-sample.png` and `p4-08-arabic-pdf-sample.png` are V2 visual references only. They are not live SG-3 evidence and not an architectural approval.

## 2. Findings and proposed dispositions

| Finding | Proposed R11 disposition |
|---|---|
| Section 9.1 Security 61 and Total 401 | Replace with Security 40 and `Total: N/A`; define the five overlapping groups as the `prior regression reporting set`; do not calculate an independent total. |
| Section 9.1.4 Security 61 | Change only the current Section 9.1.4 occurrence to Security 40; preserve the historical R4/R5 text. |
| V3-AC-08, V3-AC-13, V3-AC-28 and Section 14.3 CL-02 | Replace 401-based references with the prior regression reporting set/groups; V3-AC-13 expressly uses 40 Security tests. |
| Section 10.3 SG-0, SG-3, SG-4 and SG-6 | Replace 401-based gate references with the prior regression reporting set; SG-3 entry changes from R9 to R11 effective authorization. |
| Header metadata | Record R10 as the current authorized revision and R11 as a draft pending issuance; do not invent a draft date. |
| Sections 0.7–0.9 and Section 14.4 historical text | Preserve verbatim as history. Add Section 9.1.6 and `Current status precedence` so these records are superseded for current gates rather than silently rewritten. |
| UX-2 visual requirements | Add measurable Section 2.2.9 and align Sections 5.11 and V3-AC-06/07/08/09/11/14. Keep all 36 existing acceptance criterion IDs and all existing test IDs. |

## 3. UX-2 visual specification submitted for approval

The R11 draft adds the following measurable requirements through Section 2.2.9, without changing field meanings, the data contract, accounting results, matching/objection logic, token verification, portal permissions, controllers, or `amount_in_words`:

- PDF: A4 portrait; repeated company logo/identity header; repeated existing contact-details and `n / total` footer; separate customer/confirmation and company-approval blocks; prominent frozen-balance box; balanced two-column signature/stamp grid with fixed-height stamp box; independent framed company-approval block; result banner with exactly one selected text/visual checkbox labelled `Matching / مطابق` or `Not Matching / غير مطابق`; divided administrative-signature table; complete Arabic RTL mirroring; no full Access Token.
- Portal: clear visual hierarchy and readable badges for amount, currency, confirmation date, and state; no horizontal overflow at 360, 768, 1024, and 1440 CSS pixels; interactive targets at least 44x44 CSS pixels; readable Arabic and English text without overlap.
- Live evidence: C-03, C-04, and C-05 must come from the running module in live Odoo after update, using only paths or bounded patterns declared in N-08 under Section 3.3.2 and registered with all Section 12.1.5 metadata. Dry text-only or visually unbalanced output is rejected.

The logo and contact details must come from existing company data or local assets already declared in the accepted Stage 1 inventory or N-08. No new asset, network resource, field, or data source is authorized. If no authorized source exists, SG-3 remains BLOCKED pending an explicit source decision.

## 4. Single decision requested

Please issue one architectural decision that:

1. Approves or modifies the complete R11 draft and the full-contract audit dispositions above.
2. Approves the corrected prior-regression reporting matrix and the historical-reference precedence in Section 9.1.6 and `Current status precedence`.
3. Approves the measurable UX-2 visual specification and the asset/data-source constraint, or identifies the exact authorized logo/contact source if one is required.
4. Confirms that SG-3 entry will use R11 effective authorization after R11 issuance, exact-final-text architectural approval, Owner signature, and canonical/delivered-file SHA-256 recording.
5. Confirms that only after those conditions and a separate Owner/Executive Manager SG-3 directive may the SG-3 draft be delivered to the Executor. This request itself does not authorize execution or SG-3.

## 5. Status

This is a request for architectural decision only. R10 remains the sole authorized contract revision. R11 is a draft. SG-3 remains BLOCKED and no SG-3 execution directive has been issued.
