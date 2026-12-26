# R9 change list

Baseline: R8 — OWNER-SIGNED — 2026-12-25
Decision: ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001
Output: CONTRACT-V3-COMMERCIAL-UX-001-R9-DRAFT.md

## Affirmation

Except for the locations enumerated below, R9 is byte-for-byte identical to R8. No Feature ID, Disclosure ID, Acceptance Criteria ID, or acceptance criterion was removed. R8 and all prior historical records are preserved.

Scope note: Section 0 Document status and Execution state remain verbatim R8 because they are outside the permitted edit set; R9 gate status is stated in Section 10.3.6 and Section 14.4.1.

## Changes

### 1. Header / version

- **Nature:** Update the version header to R9 pending approval.
- **Reason from decision:** R9 must be identifiable as a draft and SG-3 must remain pending under ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001.

- **R8 text:**
```text
R8 — OWNER-SIGNED — 2026-12-25 — N-21 G1 TEST FILE REGISTRATION — SG-2 EXECUTION = NOT AUTHORIZED
```

- **R9 text:**
```text
R9 — PENDING ARCHITECT AND OWNER APPROVAL — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING R9 EFFECTIVE AUTHORIZATION
```

### 2. Section 0 / Revision

- **Nature:** Update the current revision identifier.
- **Reason from decision:** Define R9 without marking it approved or effective.

- **R8 text:**
```text
R8 — OWNER-SIGNED — 2026-12-25
Prior revision history
```

- **R9 text:**
```text
R9 — PENDING ARCHITECT AND OWNER APPROVAL
Prior revision history
```

### 3. Section 0 / Revision log

- **Nature:** Add the R9 revision record without changing prior history.
- **Reason from decision:** Preserve R8 and record the decision, scope, and effectiveness conditions.

- **Inserted before:** `Document status `

- **Added text:**
```text
R9 revision record
R9 — PENDING ARCHITECT AND OWNER APPROVAL — implements ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001 in Sections 2.1, 2.1.2, 3, 9, 10.3, 12, 12.3 and 14, plus version and revision records. R8 and all prior records are preserved. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING R9 EFFECTIVE AUTHORIZATION. R9 becomes effective only after the Executive Manager issues the complete R9, the Architect approves the exact final text, the Owner signs that exact contract, and the canonical and delivered-file SHA-256 values are computed and recorded.

```

### 4. §2.1

- **Nature:** Defer final UX-1 acceptance.
- **Reason from decision:** Implement the approved deferral of final storefront acceptance.

- **R8 text:**
```text
2.1 UX-1 — Storefront & Brand Identity (priority P1)
```

- **R9 text:**
```text
2.1 UX-1 — Storefront & Brand Identity (final acceptance deferred until after UX-2 and UX-3)
```

### 5. §2.1.1

- **Nature:** Preserve the current implementation and defer final replacement.
- **Reason from decision:** The decision preserves SG-2 as a temporary foundation and prohibits temporary corrective or destructive work.

- **R8 text:**
```text
2.1.1 The page static/description/index.html is replaced in full by one bilingual page.
```

- **R9 text:**
```text
2.1.1 The current SG-2 implementation of static/description/index.html is preserved as a temporary structural foundation. The final full replacement and completion of the bilingual storefront are deferred until after SG-3 (UX-2) and SG-4 (UX-3). No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized by this clause.
```

### 6. §2.1.2

- **Nature:** Separate internal identifiers from customer-facing content without waiving them.
- **Reason from decision:** Implement the approved sales/audit separation while preserving all identifiers and criteria internally.

- **R8 text:**
```text
2.1.2 The page contains, in both English and Arabic, the seven sections below, in this order:
```

- **R9 text:**
```text
2.1.2 The final page contains, in both English and Arabic, the seven sections below, in this order when the deferred UX-1 work is performed. Feature IDs, Disclosure IDs, Acceptance Criteria IDs, and other internal traceability identifiers shall remain in the internal contract, documentation, and acceptance evidence and shall not be rendered as customer-facing technical or audit codes. Hiding those identifiers shall not remove any function, Feature ID, Disclosure ID, or acceptance criterion.
```

### 7. §2.1.2 / Features grid

- **Nature:** Retain internal feature traceability without displaying Feature IDs.
- **Reason from decision:** The decision prohibits customer-facing internal codes without dropping Feature IDs.

- **R8 text:**
```text
One card per existing product capability, each card traceable to a feature ID in Section 11
```

- **R9 text:**
```text
One card per existing product capability, with internal traceability to the feature ID in Section 11 preserved in internal documentation and acceptance evidence; no internal Feature ID is displayed to the customer
```

### 8. §2.1.2 / Known limitations

- **Nature:** Preserve disclosure content and IDs internally while removing internal codes from the customer page.
- **Reason from decision:** Implement the approved separation without dropping Disclosure IDs or approved disclosures.

- **R8 text:**
```text
LIM-A, L-2 / IDR-11, L-3, L-5, in the approved wording of Section 11
```

- **R9 text:**
```text
The approved known-limitations content of Section 11, with LIM-A, L-2 / IDR-11, L-3 and L-5 and all other Disclosure IDs preserved in internal documentation and acceptance evidence; customer-facing content uses understandable commercial wording without displaying internal identifiers
```

### 9. §2.1

- **Nature:** Add the deferred final acceptance and commercial review rule.
- **Reason from decision:** Implement the approved product-first and customer-vision principles.

- **Inserted before:** `2.2 UX-2 — PDF & Portal Experience (priority P2) `

- **Added text:**
```text
2.1.6 Final UX-1 acceptance shall occur only after UX-2 and UX-3 and shall include customer-value, usability, and commercial review in addition to technical conformance. Live verification within Odoo and preservation of all internal traceability and acceptance evidence are mandatory.

```

### 10. §3

- **Nature:** Add the deferred SG-2 boundary and revised gate sequence.
- **Reason from decision:** Implement the decision’s stage-order and temporary-foundation requirements without changing file allowlists.

- **Inserted before:** `3.1 Rule of enumeration.`

- **Added text:**
```text
3.0 Deferred SG-2 boundary. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED. Its current implementation is preserved as a temporary structural foundation. No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized. Following the closed SG-0 baseline, the revised gate sequence is SG-1 → SG-3 (UX-2) → SG-4 (UX-3) → Final SG-2 Acceptance (UX-1) → SG-5 (UX-4) → SG-6 (Regression & Release). The final UX-1 write-set and live evidence shall be completed only after UX-2 and UX-3. All files and boundaries in Sections 3.2 and 3.3 remain in force except as expressly stated in this Section 3.

```

### 11. §9.2 / G1 run timing

- **Nature:** Move final G1 acceptance timing after SG-4 while retaining SG-6.
- **Reason from decision:** Align the G1 test schedule with deferred final SG-2 acceptance without dropping V3-T-SF or V3-AC identifiers.

- **R8 text:**
```text
V3-AC-01 to 05
SG-2, SG-6
```

- **R9 text:**
```text
V3-AC-01 to 05
Initial SG-2 implementation; final SG-2 acceptance after SG-4; SG-6
```

### 12. §9.2

- **Nature:** Require final G1 revalidation after SG-4.
- **Reason from decision:** Implement live Odoo verification and preserve every original G1 requirement.

- **Inserted before:** `9.3 Evidence required per test group `

- **Added text:**
```text
9.2.5 Final SG-2 acceptance after SG-4 requires the original G1 tests and acceptance criteria to be revalidated against the final storefront, including live verification within Odoo and the required live screenshots and evidence register. Deferral does not waive any G1 test or acceptance criterion.

```

### 13. §10.3 / sequence

- **Nature:** Replace the sequential gate rule with the approved deferred sequence.
- **Reason from decision:** Implement SG-1 → SG-3 → SG-4 → final SG-2 → SG-5 → SG-6 while retaining gate stops.

- **R8 text:**
```text
Execution is divided into seven closed sequential stages. The seven gates SG-0 to SG-6 are mandatory stop points for the Executor. At every gate the Executor delivers the gate artefact and stops. Working ahead is forbidden.
```

- **R9 text:**
```text
Execution remains subject to mandatory gate stop points. Following the closed SG-0 baseline, the authorized sequence is SG-1 → SG-3 (UX-2) → SG-4 (UX-3) → Final SG-2 Acceptance (UX-1) → SG-5 (UX-4) → SG-6 (Regression & Release). SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED and its current implementation is preserved as a temporary structural foundation. No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized by this clause. At every gate the Executor delivers the gate artefact and stops. Working ahead is forbidden except for the controlled SG-3 opening expressly authorized by this Section 10.3.
```

### 14. §10.3 / SG-2 row

- **Nature:** Defer final SG-2 acceptance and require final live evidence after UX-2 and UX-3.
- **Reason from decision:** Implement the deferred SG-2 gate without waiving its original acceptance requirements.

- **R8 text:**
```text
SG-2
UX-1 Storefront
SG-1 accepted by the Owner / Executive Manager
New bilingual storefront; group G1 tests at 0/0/0; the storefront captures of Section 12
```

- **R9 text:**
```text
SG-2
UX-1 Storefront — DEFERRED FINAL ACCEPTANCE
SG-1 accepted by the Owner / Executive Manager; initial implementation preserved as a temporary structural foundation; final acceptance deferred until after SG-4
Final bilingual storefront; group G1 tests at 0/0/0; live Odoo storefront captures and evidence of Section 12 after UX-2 and UX-3; formal Owner / Executive Manager acceptance
```

### 15. §10.3 / SG-3 entry condition

- **Nature:** Allow controlled SG-3 opening before final SG-2 acceptance.
- **Reason from decision:** Implement the decision’s conditions for opening SG-3 after SG-1 under effective R9 authorization.

- **R8 text:**
```text
SG-2 accepted by the Owner / Executive Manager
```

- **R9 text:**
```text
SG-1 accepted and closed; R9 effective authorization; Owner approval of the revised gate sequence; Executive Manager authorized SG-3 directive; applicable SG-3 scope, file boundaries, acceptance criteria, and evidence requirements satisfied
```

### 16. §10.3 / SG-5 entry condition

- **Nature:** Require final SG-2 acceptance before SG-5.
- **Reason from decision:** Implement the approved sequence in which final SG-2 acceptance follows SG-4 and precedes SG-5.

- **R8 text:**
```text
SG-4 accepted by the Owner / Executive Manager
```

- **R9 text:**
```text
SG-4 accepted and final SG-2 acceptance recorded by the Owner / Executive Manager
```

### 17. §10.3.3

- **Nature:** Clarify version-change timing under deferred final acceptance.
- **Reason from decision:** Keep the initial SG-2 version change consistent with SG-3 proceeding before final SG-2 acceptance.

- **R8 text:**
```text
The version string is changed to 18.0.3.0.0 in the A-01 file only at SG-2, and the change set records it there.
```

- **R9 text:**
```text
The version string is changed to 18.0.3.0.0 in the A-01 file only at the initial SG-2 implementation and is recorded in the change set. Deferral of final SG-2 acceptance does not authorize another version change or waive any requirement.
```

### 18. §10.3.6

- **Nature:** Add R9 gate status and the limit of controlled SG-3 opening.
- **Reason from decision:** Implement the decision’s gate states and prevent SG-3 opening from being treated as SG-2 acceptance.

- **Inserted before:** `11. Constraint and commercial disclosure register `

- **Added text:**
```text
10.3.6 R9 gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING R9 EFFECTIVE AUTHORIZATION. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation.

```

### 19. §12.1.7

- **Nature:** Require final live Odoo evidence after UX-2 and UX-3 and separate internal identifiers.
- **Reason from decision:** Implement the deferred final storefront evidence and customer-facing/internal separation requirements.

- **Inserted before:** `12.2 Required captures `

- **Added text:**
```text
12.1.7 Final SG-2 acceptance is deferred until after SG-3 and SG-4. The final storefront layout, commercial copy, responsive presentation, live Odoo screenshots, and final UX-1 acceptance evidence shall be completed and rechecked after UX-2 and UX-3. Current SG-2 captures are preserved as temporary evidence and do not constitute final acceptance. Final evidence shall include live verification within the Odoo application and the required live screenshot register. Customer-facing content shall not display internal Feature IDs, Disclosure IDs, Acceptance Criteria IDs, test names, or audit terminology; those identifiers remain preserved in internal documentation and acceptance evidence.

```

### 20. §12.3

- **Nature:** Separate internal audit evidence from the commercial delivery package.
- **Reason from decision:** Implement the approved archive/evidence separation while preserving the original N-09 bundle contents and all identifiers.

- **Inserted before:** `13. V3 release freeze and fingerprint verification `

- **Added text:**
```text
12.3.1 The bundle described above is the internal audit and acceptance evidence bundle. It remains linked to Feature IDs, Disclosure IDs, Acceptance Criteria IDs, and acceptance evidence and is excluded from the commercial delivery package.
12.3.2 The commercial delivery package shall contain only customer-facing commercial artefacts and shall exclude internal audit records, contracts, gate records, governance documents, and internal test/audit evidence. No internal traceability identifier or acceptance criterion is waived or removed by this separation.

```

### 21. §14.1.1

- **Nature:** Separate internal audit delivery from the commercial delivery package.
- **Reason from decision:** Implement the approved commercial archive/evidence separation without dropping delivery obligations.

- **R8 text:**
```text
14.1.1 The Executor delivers one evidence bundle per Section 12.3, one archive, one change set and one capture register. Nothing is delivered as several partial bundles.
```

- **R9 text:**
```text
14.1.1 The Executor delivers one internal evidence bundle per Section 12.3, one archive, one change set and one capture register. The internal evidence bundle and governance/audit records are delivered only to the internal audit channel and are excluded from the commercial delivery package. Nothing is delivered as several partial bundles within the applicable package.
```

### 22. §14.3.2

- **Nature:** Add the final SG-2 acceptance review after SG-4 and before SG-5.
- **Reason from decision:** Implement the decision’s final acceptance review while preserving independent final V3 closure after SG-6.

- **Inserted before:** `14.4 What remains NOT DECLARED after this contract `

- **Added text:**
```text
14.3.2 Final SG-2 acceptance shall be reviewed and formally recorded by the Owner and Executive Manager after SG-4 and before SG-5. It shall include final Arabic and English commercial presentation, responsive layout and readability, removal of internal technical and audit terminology from customer-facing content, live verification within Odoo, required live screenshots and evidence register, preservation of internal traceability identifiers, and confirmation that the commercial delivery package excludes internal audit records and governance documents. SG-2 remains unaccepted until that formal record exists. Final V3 closure remains an independent architectural decision after SG-6 under Section 14.3.1.

```

### 23. §14.4.1

- **Nature:** Add the R9 pending-authorization condition without rewriting historical status text.
- **Reason from decision:** Keep SG-3 pending until R9 approval, Owner signature, and hash recording as required by the decision.

- **Inserted before:** `Annex A — Decisions taken under the Section 8 delegation, submitted for ratification `

- **Added text:**
```text
14.4.1 R9 gate status is stated in Section 10.3.6. SG-3 remains PENDING until the complete R9 text is issued by the Executive Manager, approved by the Architect, signed by the Owner, and its canonical and delivered-file SHA-256 values are computed and recorded. No SG-3 execution is authorized by this draft.


```

## Verification

- Reverse application of every listed operation reproduced the R8 bytes exactly.
- Identifier comparison found no missing Feature ID, Disclosure ID, Acceptance Criteria ID, or other tracked identifier.
- BOM and CRLF line endings were preserved.
- This is a pending R9 draft; SG-3 is not open and no SG-3 execution directive is issued.
