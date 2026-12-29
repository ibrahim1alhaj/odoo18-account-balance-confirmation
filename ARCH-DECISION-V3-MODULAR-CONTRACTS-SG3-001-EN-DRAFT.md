# ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001
## English formalization draft for Executive Manager issuance

**Status:** DRAFT FOR EXECUTIVE MANAGER ISSUANCE — NOT ISSUED
**Architectural ruling in the source decision:** approved in principle
**Execution authorization:** NOT GRANTED
**Project:** `account_balance_confirmation`
**Initiative:** V3.0 — Commercial UX & Storefront Polish
**Target version:** `18.0.3.0.0`
**Historical reference contract:** `CONTRACT-V3-COMMERCIAL-UX-001` — R10
**Source decision:** `ARCH-DECISION-V3-MODULAR-CONTRACTS-SG3-001.md`
**Source decision SHA-256:** `ca8629ed7ab63811b6e12fa93107fb925d2bb96ceac051ab8d16c3cad49a30eb`
**Issuing authority:** Architect / Executive Manager, subject to the approval sequence in Section 8

This document is the English formalization of the uploaded Arabic architectural decision. It preserves the decision identifier and its architectural ruling. The English copy remains a draft until the Executive Manager issues the final central decision. It does not amend R10, approve the final SG-3 contract, or authorize execution.

## 1. Architectural ruling

The Architect approves ending operational reliance on one inflated contract and transitioning to independent, short contracts for each gate, with a fixed central architectural reference and a unified change and acceptance register.

This decision does not cancel R10, weaken its provisions, or reopen the Frozen Core. It separates three classes of documents:

1. **Reference contract R10:** preserved unchanged as the historical baseline, the record of decisions, and the original boundaries.
2. **Central architectural decision:** records fixed principles, the approved sequence, non-negotiable boundaries, and dependencies between stages.
3. **Independent execution contracts:** one contract per gate, defining its scope, permitted files, tests, acceptance criteria, evidence, and authorization.

An independent contract may not replace or dilute a fixed architectural rule merely because the document is shortened. The reduction is in document length, not in the precision of controls or verifiability.

## 2. SG-3 review — UX-2 (PDF & Portal)

### 2.1 Stage scope

SG-3 retains the previously approved UX-2 scope while separating visual improvement from redesign of accounting functions.

**UX-2 — PDF & Portal includes:**

- improvement of Arabic and English PDF report output;
- improvement of the partner portal experience when reviewing, confirming, or disputing a balance;
- improvement of data ordering, visual sequence, readability, and responsiveness to different screen sizes;
- preservation of the frozen balance basis, document states, signature, evidence, and access permissions;
- verification that existing accounting and security functions do not regress; and
- verification inside the actual Odoo application, rather than reliance only on template inspection or synthetic images.

SG-3 does **not** authorize redesign of balance computation, the token lifecycle, partner permissions, document states, or send/confirm/objection logic. Any modification affecting those constants must be raised as a separate architectural change.

### 2.2 Binding visual and commercial standards

The five principles proposed by the Owner in the request to reorder the gates are established as acceptance standards, not recommendations:

| Standard | Binding ruling |
|---|---|
| Product first | No visual improvement may display incomplete functionality or claim a capability that does not exist. |
| Separation of sales and audit | Feature IDs, Disclosure IDs, test names, and audit codes must not appear in the customer interface. |
| Live verification | The interface and report must be inspected inside actual Odoo and supported by evidence. |
| Delivery purity | Internal audit files, contracts, and logs must not enter the customer-facing commercial archive. |
| Business vision | Acceptance requires perceptible visual and functional quality, not only passage of technical tests. |

A further direct standard applies: **financial outputs must look like trustworthy business documents, not technical printouts or test screens.**

#### 2.2.1 PDF

The report must achieve the following:

- clear company and counterparty identity;
- clear report date, balance, and currency;
- visual distinction of the balance to be confirmed;
- a logical order for accounting information, signature, and acknowledgment;
- Arabic RTL support without overlap, incorrect mirroring, or clipped words;
- consistent Arabic and English report structure, while respecting language-specific behavior;
- balanced spacing, consistent typography, margins, and tables;
- no internal technical elements or data unnecessary to the commercial recipient; and
- acceptable printed quality on paper and clear content when the PDF is viewed on screen.

#### 2.2.2 Portal

The portal must achieve the following:

- a clear reason for receiving the confirmation request;
- a clear balance to be reviewed;
- a clear distinction between confirmation and dispute;
- only the fields necessary for each step;
- clear buttons with understandable commercial labels;
- no crowded cards, broken text, or displayed program code;
- usability on desktop and mobile displays;
- clear result messages, including success and error messages; and
- preservation of access and permission safety, without leakage of other partners' data.

The uploaded browser images are illustrative references for the desired presentation level. They are not captures of the current product and are not acceptance evidence.

## 3. Acceptance standard

SG-3 must not be declared successful merely because technical tests pass. Three layers must be verified:

1. **Functional:** approved functions operate without regression.
2. **Visual:** outputs meet the specified visual standards and are proven by actual evidence.
3. **Business UX:** an accountant and a partner can understand the step, balance, and result without external technical explanation.

Any criterion that cannot be verified because the environment, data, or user evidence is missing is `BLOCKED` or `UNVERIFIED`. It must never be converted to `PASS` by assumption.

## 4. File boundaries and registration

The following principle is approved:

Every new or modified source or test file must be explicitly listed in the gate contract before it is created or modified. Presence of a file in a project folder or evidence folder is not permission to modify it.

The SG-3 contract must contain a change-set table with these fields:

| Field | Required content |
|---|---|
| `ID` | Stable change identifier |
| `Exact path` | Full path |
| `Purpose` | Reason for the file's existence |
| `Change type` | `Create`, `Modify`, or `Read-only` |
| `Scope` | UX-2 only |
| `Test mapping` | Associated tests |
| `Manifest` | Registration state |
| `Fingerprint` | Required when the file is created or modified |
| `Frozen status` | Whether the file is frozen |

The following are prohibited:

- modification of Frozen Core files or accepted V2 files;
- modification of V1 tests or weakening of assertions;
- modification of frozen tests to force a passing result;
- addition of files outside the approved Change Set;
- reuse of a previous gate's evidence as new success evidence; and
- changes to environment configuration, permissions, or database rules outside the approved scope.

**Path qualification:** this decision does not settle the exact SG-3 file paths or new UX-2 test names by itself. They must be extracted from the governing R10 file table and repository inspection, then included in the independent contract. No path may be invented and represented as frozen or approved.

## 5. Required SG-3 test matrix

The independent contract must convert UX-2 requirements into a matrix that can be executed and audited.

| Required group | Coverage | Acceptance condition |
|---|---|---|
| PDF Arabic | RTL, text, numbers, balance, date, signature | Visually correct report with correct content |
| PDF English | English language, financial content, printing | No regression from the accepted version |
| PDF Layout | Pages, margins, tables, text wrapping | No overlap, clipping, or broken layout |
| Portal Confirm | Balance review and confirmation | Correct state, data, and effect |
| Portal Dispute | Enter amount and reason | Dispute is saved without changing the frozen balance |
| Portal Responsive | Desktop and mobile display | Clear reading and interaction |
| Portal Security | Access according to partner and state | No leakage and no permission bypass |
| Regression | Frozen accounting and security functions | No regression of previous functions |
| Live UX | Experience inside Odoo | Commercial usability is proven |

Actual test-group names and counts must be determined after review of R10 and the repository. No default counts may be inserted into the contract.

## 6. Required independent contract structure

The SG-3 independent contract must be short and self-contained and must contain the following sections:

1. Contract Identity & Authority
2. Architectural References
3. Scope — UX-2 PDF & Portal
4. Explicit Exclusions
5. Frozen Core & Change Boundaries
6. Authorized File Change Set
7. Functional Acceptance Matrix
8. Visual & Commercial Acceptance Matrix
9. Test Groups & Exact Test Paths
10. Execution Environment & Safety
11. Evidence Requirements
12. Independent Audit & Acceptance
13. Change Control
14. Gate Status & Closure

The Executive Manager must attach or expressly cross-reference:

- a Feature ID / Disclosure ID / Acceptance Criteria mapping table;
- an inventory of execution, test, and evidence files;
- the actual required tests and their run commands;
- the Arabic and English PDF standard;
- the desktop and mobile Portal standard;
- the live Odoo test plan;
- a risk and dependency register;
- separation of commercial delivery files from internal audit files; and
- a fingerprint preservation plan for files and evidence.

The attachment must also contain a clear statement of what will not change.

## 7. Model for the remaining independent contracts

The fixed reference remains R10 plus the architectural decisions. The independent contracts are:

- SG-3 — UX-2 PDF & Portal;
- SG-4 — UX-3 Accountant Experience;
- SG-2 Final Acceptance — UX-1 Storefront;
- SG-5 — UX-4 Documentation; and
- SG-6 — Regression & Release.

Each contract must be self-contained for its execution scope while remaining linked to the central reference for boundaries, acceptance standards, and permitted changes. Each contract need not repeat the R1-to-R10 history. It must identify only:

- the current scope;
- the governing relevant decisions;
- permitted files;
- acceptance criteria;
- dependencies;
- required evidence; and
- the current gate status.

## 8. Approval procedure

The current architectural ruling approves the structure, principles, and general SG-3 scope. It does **not** approve the final SG-3 contract and does **not** authorize execution.

The required procedure is:

1. Preserve R10 unchanged as the historical reference.
2. The Executive Manager issues the final central architectural decision.
3. Prepare the independent SG-3 contract according to the scope and boundaries above.
4. Review the contract against R10, the deferred SG-2 decisions, and the commercial quality rules.
5. Review all references, numbers, Feature IDs, Disclosure IDs, and the test matrix.
6. Submit the contract to the Architect for final text and file-boundary review.
7. The Owner signs the matching version.
8. Record the approved version's SHA-256 fingerprint and preserve the signed copy and approval record.
9. The Executive Manager issues the specific SG-3 directive only after approval is complete.

**No execution delegation is permitted before these steps are complete.**

## 9. Project status after this decision

| Item | Status |
|---|---|
| R10 | Preserved as historical reference |
| Modular gate contracts | Approved architecturally in principle |
| SG-1 | `CLOSED — ACCEPTED` |
| SG-2 | `INCOMPLETE — FINAL ACCEPTANCE DEFERRED` |
| SG-3 | UX-2 scope approved architecturally — independent execution contract required |
| SG-4 | `NOT OPEN` |
| Product Acceptance | `NOT DECLARED` |
| Phase Closure | `NOT DECLARED` |
| Commercial Release Readiness | `NOT DECLARED` |

## Architectural conclusion

Approval of the independent-contract system is effective in principle. Approval of the SG-3 scope and quality standards is an architectural decision. Execution authorization remains pending issuance of the independent contract, its review, signature, fingerprint recording, and the specific Executive Manager directive.

This prevents recurrence of an inflated contract and contradictory references, preserves the baseline, and makes each gate reviewable, executable, and acceptable without reopening project history.
