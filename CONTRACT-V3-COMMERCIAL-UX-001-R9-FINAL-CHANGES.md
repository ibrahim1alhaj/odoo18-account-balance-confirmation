# R9 final change list — draft to Owner-signed final

Baseline: R9 draft — SHA-256 f8ec1bd05c35c40e1491d11ba055295b70ba80eb5af340e1635c8fb64fafedda
Architectural approval: ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001
Owner signature date: 2026-12-26
Output: CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md

## Affirmation

Every change is confined to the formal version/status lines in the header, Section 0, Section 10.3.6 and Section 14.4.1, and to the R9 approval/signature/issuance rows. No substantive contract content, scope, gate order, Feature ID, Disclosure ID, Acceptance Criteria ID, or acceptance criterion was changed. R8 is retained in the historical record and as prior status inside R9.

## Changes

### 1. Header / version

- **Nature:** Update only the formal R9 version/status header.
- **Reason:** Record the Owner signature dated 2026-12-26 and keep SG-3 pending an independent execution directive.

- **Draft text:**
```text
R9 — PENDING ARCHITECT AND OWNER APPROVAL — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING R9 EFFECTIVE AUTHORIZATION
```

- **Final text:**
```text
R9 — OWNER-SIGNED — 2026-12-26 — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING INDEPENDENT EXECUTION DIRECTIVE
```

### 2. Section 0 / Revision

- **Nature:** Update only the formal revision identifier.
- **Reason:** Define R9 as Owner-signed on 2026-12-26.

- **Draft text:**
```text
R9 — PENDING ARCHITECT AND OWNER APPROVAL
Prior revision history
```

- **Final text:**
```text
R9 — OWNER-SIGNED — 2026-12-26
Prior revision history
```

### 3. Section 0 / Revision log

- **Nature:** Update only the R9 revision/status record.
- **Reason:** Record both architectural decisions, the Owner signature date, R8 preservation, and the independent SG-3 directive requirement.

- **Draft text:**
```text
R9 — PENDING ARCHITECT AND OWNER APPROVAL — implements ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001 in Sections 2.1, 2.1.2, 3, 9, 10.3, 12, 12.3 and 14, plus version and revision records. R8 and all prior records are preserved. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING R9 EFFECTIVE AUTHORIZATION. R9 becomes effective only after the Executive Manager issues the complete R9, the Architect approves the exact final text, the Owner signs that exact contract, and the canonical and delivered-file SHA-256 values are computed and recorded.
```

- **Final text:**
```text
R9 — OWNER-SIGNED — 2026-12-26 — implements ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001 and ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001 in Sections 2.1, 2.1.2, 3, 9, 10.3, 12, 12.3 and 14, plus version and revision records. R8 and all prior records are preserved as historical records and prior status within this revision. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. R9 became effective after the Executive Manager issued the complete R9, the Architect approved the exact final text, the Owner signed that exact contract on 2026-12-26, and the canonical and delivered-file SHA-256 values were computed and recorded.
```

### 4. Section 0 / Document status

- **Nature:** Update only the current document-status line.
- **Reason:** Record R9 as the sole authorized revision while retaining R8 as a historical revision and prior status.

- **Draft text:**
```text
R8 — OWNER-SIGNED — 2026-12-25 — the single contract file. The Owner approved and signed the final R8 text on 2026-12-25, including the architect-approved N-21 addition verbatim; the SHA-256 of the signed R8 content is recorded by the Executive Manager in the delivery record of 2026-12-25, and the Owner's approval of this exact authorized copy is documented. R8 is the sole authorized contract revision. This revision does not authorize SG-2 execution. SG-2 execution = NOT AUTHORIZED.
```

- **Final text:**
```text
R9 — OWNER-SIGNED — 2026-12-26 — the single contract file. The Owner approved and signed the final R9 text on 2026-12-26 under ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001; the SHA-256 of the signed R9 content is recorded by the Executive Manager in the delivery record of 2026-12-26, and the Owner's approval of this exact authorized copy is documented. R9 is the sole authorized contract revision. R8 is preserved as a historical revision and prior status. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this revision.
```

### 5. Section 0 / Prior document status

- **Nature:** Preserve the R8 document-status line verbatim as prior status.
- **Reason:** Implement the Owner-selected replacement while retaining R8 in the historical record.

- **Inserted before:** `Prior document status (R6) `

- **Added text:**
```text
Prior document status (R8)
R8 — OWNER-SIGNED — 2026-12-25 — the single contract file. The Owner approved and signed the final R8 text on 2026-12-25, including the architect-approved N-21 addition verbatim; the SHA-256 of the signed R8 content is recorded by the Executive Manager in the delivery record of 2026-12-25, and the Owner's approval of this exact authorized copy is documented. R8 is the sole authorized contract revision. This revision does not authorize SG-2 execution. SG-2 execution = NOT AUTHORIZED.

```

### 6. Section 0 / Execution state

- **Nature:** Update only the current execution-status line.
- **Reason:** Record R9 signature and keep SG-3 pending an independent execution directive.

- **Draft text:**
```text
R8 — OWNER-SIGNED — 2026-12-25 — sole authorized contract revision. SG-2 = OPEN; SG-2 execution = NOT AUTHORIZED. SG-3 = NOT OPEN.
```

- **Final text:**
```text
R9 — OWNER-SIGNED — 2026-12-26 — sole authorized contract revision. SG-1 = CLOSED — ACCEPTED; SG-2 = INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 = PENDING INDEPENDENT EXECUTION DIRECTIVE; SG-4 = NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness = NOT DECLARED.
```

### 7. Section 0 / Prior execution state

- **Nature:** Preserve the R8 execution-status line verbatim as prior status.
- **Reason:** Implement the Owner-selected replacement while retaining R8 in the historical record.

- **Inserted before:** `Prior execution state (R6) `

- **Added text:**
```text
Prior execution state (R8)
R8 — OWNER-SIGNED — 2026-12-25 — sole authorized contract revision. SG-2 = OPEN; SG-2 execution = NOT AUTHORIZED. SG-3 = NOT OPEN.

```

### 8. Section 0.1 / Architect approval

- **Nature:** Add only the R9 architectural approval record.
- **Reason:** Record ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001 without changing prior approval rows.

- **Inserted before:** `Execution authorization status `

- **Added text:**
```text
Architect — R9 conditional approval
CONDITIONAL ARCHITECTURAL APPROVAL — R9 CONTENT ACCEPTED — approves the R9 content and pre-approves only formal version, status, signature-date, and issuance-data updates without a second architectural review, provided the final text matches the approved R9 content verbatim and no other content, scope, or gate order is changed
Not stated in the supplied architectural decision
ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001

```

### 9. Section 0.1 / Owner signature

- **Nature:** Add only the R9 Owner signature record.
- **Reason:** Record the explicit Owner signature dated 2026-12-26 and R8 preservation.

- **Inserted before:** `Execution authorization status `

- **Added text:**
```text
Owner — R9 signature
The Owner approved and signed the final R9 revision of this contract (R9 — OWNER-SIGNED — 2026-12-26), replaced the current authorized version with R9, and approved R8 as a preserved historical revision and prior status within R9
2026-12-26
Written Owner signature declaration in the chat record of the task, dated 2026-12-26

```

### 10. Section 0.1 / Executive Manager issuance

- **Nature:** Add only the R9 issuance record.
- **Reason:** Record final issuance and computation of canonical and delivered-file hashes.

- **Inserted before:** `Execution authorization status `

- **Added text:**
```text
Executive Manager — R9
Issued the complete final R9 contract, recorded the Owner signature declaration and ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001, and computed the canonical and delivered-file SHA-256 values
2026-12-26
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5

```

### 11. §10.3.6

- **Nature:** Update only the formal R9 gate-status line.
- **Reason:** Record R9 signature and keep SG-3 pending an independent execution directive.

- **Draft text:**
```text
10.3.6 R9 gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING R9 EFFECTIVE AUTHORIZATION. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation.
```

- **Final text:**
```text
10.3.6 R9 gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING INDEPENDENT EXECUTION DIRECTIVE. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation. R9 is Owner-signed on 2026-12-26 under ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001; no SG-3 execution directive is issued by this revision.
```

### 12. §14.4.1

- **Nature:** Update only the formal R9 pending/effectiveness status line.
- **Reason:** Record R9 effectiveness and preserve the requirement for an independent SG-3 execution directive.

- **Draft text:**
```text
14.4.1 R9 gate status is stated in Section 10.3.6. SG-3 remains PENDING until the complete R9 text is issued by the Executive Manager, approved by the Architect, signed by the Owner, and its canonical and delivered-file SHA-256 values are computed and recorded. No SG-3 execution is authorized by this draft.
```

- **Final text:**
```text
14.4.1 R9 gate status is stated in Section 10.3.6. R9 was issued by the Executive Manager, approved by the Architect under ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001, and signed by the Owner on 2026-12-26; its canonical and delivered-file SHA-256 values are computed and recorded. SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this revision.
```

## Verification

- Reverse application of every listed operation reproduced the R9 draft bytes exactly.
- Identifier preservation check passed.
- R8 remains in the Git history and as prior status inside R9; the R9 draft and its original change list were not modified.
- No SG-3 execution directive was issued and SG-3 was not opened.

## Hashes

- Canonical/legal SHA-256 (UTF-8, LF, no BOM): `afeec9ce1ce70b5d898526e5f68c2a4f5149f7df5e9c0d29e88c7b6c9b1493ce`
- Delivered-file SHA-256 (raw uploaded bytes, BOM and CRLF preserved): `e3429d0a57d4f98a56b80a904eab5985b0e4d5c720d2df4d1978e21cf5e99fe5`
- Delivered-file size: `118982` bytes; line count: `1397`.
