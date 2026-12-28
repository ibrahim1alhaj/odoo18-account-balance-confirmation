CONTRACT-V3-COMMERCIAL-UX-001
R11 — DRAFT FOR ARCHITECT REVIEW — PENDING EXECUTIVE MANAGER ISSUANCE AND OWNER SIGNATURE — SG-2 DEFERRED FINAL ACCEPTANCE — SG-3 PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE
Project: account_balance_confirmation Initiative: V3.0 — Commercial UX & Storefront Polish Task ID: V3-COMMERCIAL-UX-001 Contract number: CONTRACT-V3-COMMERCIAL-UX-001 Baseline release — FROZEN: 18.0.2.0.0 Baseline archive: account_balance_confirmation-18.0.2.0.0.zip Baseline SHA-256: c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29 Target release: 18.0.3.0.0 Governing scope decision: ARCH-DECISION-V3-SCOPE-001 Contract approval decision: ARCH-DECISION-V3-CONTRACT-APPROVAL-001 — 2026-12-16 — conditional approval, single-pass review SG-0 amendment decision: ARCH-DECISION-V3-SG0-R4-001 — 2026-12-16 — issues R4; approval of the amendment only, not acceptance of SG-0 and not permission to open SG-1 SG-0 test-run amendment decision: ARCH-DECISION-V3-SG0-C5-002 — 2026-12-17 — accepts the C5 diagnosis and authorizes R5 for the SG-0 isolated test-run mode; approval of the amendment only, not acceptance of SG-0 and not permission to open SG-1 SG-0 reference-transition decision: ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005 — 2026-12-19 — approves the R6 change in principle and the atomic transition mechanism; R6 approved and signed by the Owner on 2026-12-19, subject to Section 0.9 item 10; not acceptance of SG-0 and not permission to open SG-1 Governing constitution: AGENTS.md V2.1 (Chapters 3, 6, 10, 13) Contract author: Executive Manager Date of draft: PENDING — R11 DRAFT Revision issued: R10 — OWNER-SIGNED on 2026-12-27; R11 is a draft pending issuance Final authorized revision: R10 — OWNER-SIGNED on 2026-12-27; R11 is not authorized Date of final authorized revision: 2026-12-27 Contract language: English only (AGENTS.md V2.1, Chapter 13.1) Canonical path from the Odoo root: custom-addons/account_balance_confirmation/docs/execute/CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md

0. Contract control
Item
Value
Revision
R11 — DRAFT — PENDING ISSUANCE — NOT OWNER-SIGNED
Prior revision history
R5 — 2026-12-17 — issued under ARCH-DECISION-V3-SG0-C5-002: C5 adds Section 0.8 and Section 9.1.5, the SG-0-only isolated two-process test-run mode for the 401 baseline run, with its pre-flight PDF asset check, its raw-run evidence logging, its binding limits and its success conditions. All R4 content not named in this item is unchanged (R4: C1 to C4 — V3-AC-06 keeps the two existing QWeb templates report_balance_confirmation and report_balance_ar with their identifiers, report actions and one unchanged data contract; A-08 permits visual structure and styling inside the A-04 report templates and the A-05 portal template only, with no new CSS/SCSS file for report or portal, no asset bundle and no assets key in __manifest__.py; the execution reference is the direct extraction of the approved V2 archive 18.0.2.0.0 with the fixed Section 4.1.2–4.1.4 fingerprints and the P1-F comparison rule; Section 9.1.4 authorizes report.url at http://127.0.0.1:<http-port> in new isolated test rules and a full five-group rerun of all 401 tests on the unmodified V2 extraction. R3 content not named there is unchanged: the seven mandatory corrections ARCH-R2-01 to ARCH-R2-07 and the verbatim Section 0.2 authorization text) C1 V3-AC-06 keeps the two existing QWeb templates report_balance_confirmation and report_balance_ar with their identifiers, report actions and one unchanged data contract; C2 A-08 permits visual structure and styling inside the A-04 report templates and the A-05 portal template only, with no new CSS/SCSS file for report or portal, no asset bundle and no assets key in __manifest__.py; C3 sets the execution reference to the direct extraction of the approved V2 archive 18.0.2.0.0 and fixes the Section 4.1.2–4.1.4 fingerprints and the P1-F comparison rule; C4 adds Section 9.1.4, a SG-0-only authorization for report.url at http://127.0.0.1:<http-port> in new isolated test rules and a full five-group rerun of all 401 tests on the unmodified V2 extraction. All R3 content not named in those four items is unchanged (R3: the seven mandatory corrections ARCH-R2-01 to ARCH-R2-07 and the verbatim Section 0.2 authorization text)
R9 revision record
R9 — OWNER-SIGNED — 2026-12-26 — implements ARCH-DECISION-V3-SG2-DEFERRED-CLOSURE-001 and ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001 in Sections 2.1, 2.1.2, 3, 9, 10.3, 12, 12.3 and 14, plus version and revision records. R8 and all prior records are preserved as historical records and prior status within this revision. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. R9 became effective after the Executive Manager issued the complete R9, the Architect approved the exact final text, the Owner signed that exact contract on 2026-12-26, and the canonical and delivered-file SHA-256 values were computed and recorded.
R10 revision record
R10 — OWNER-SIGNED — 2026-12-27 — implements the supplied R10 architectural decision, SHA-256 3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64, in Sections 3.3 and 3.3.2, plus version and revision records. R9 and all prior records are preserved as historical records and prior status within this revision. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. R10 became effective after the Executive Manager issued the complete R10, the Architect approved the R10 content under the supplied R10 architectural decision, the Owner signed that exact contract on 2026-12-27, and the canonical and delivered-file SHA-256 values were computed and recorded.
R11 draft revision record
R11 — DRAFT — PENDING EXECUTIVE MANAGER ISSUANCE, ARCHITECT REVIEW OF THE EXACT FINAL TEXT, OWNER SIGNATURE, AND CANONICAL/DELIVERED-FILE SHA-256 RECORDING — implements the requested full-contract audit, corrected prior-regression reporting matrix, current-status references, and measurable UX-2 visual specification. R10 remains the sole authorized contract revision and is preserved unchanged. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE. This draft does not authorize implementation, execution, gate acceptance, phase closure, product acceptance, or commercial release.
Current status precedence
Historical revision records and SG-0-only authorization or gate-status text are preserved for history and do not open or close a current gate. Current gate status is stated in Sections 10.3.6 and 14.4.1; Product Acceptance, Phase Closure, Commercial Release Readiness, and Final Architectural Closure remain NOT DECLARED.
Document status
R10 — OWNER-SIGNED — 2026-12-27 — the single contract file. The Owner approved and signed the final R10 text on 2026-12-27 under the supplied R10 architectural decision (SHA-256 3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64); the SHA-256 of the signed R10 content is recorded by the Executive Manager in the delivery record of 2026-12-27, and the Owner's approval of this exact authorized copy is documented. R10 is the sole authorized contract revision. R9 is preserved as a historical revision and prior status. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this revision.
Prior document status (R9)
R9 — OWNER-SIGNED — 2026-12-26 — the single contract file. The Owner approved and signed the final R9 text on 2026-12-26 under ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001; the SHA-256 of the signed R9 content is recorded by the Executive Manager in the delivery record of 2026-12-26, and the Owner's approval of this exact authorized copy is documented. R9 is the sole authorized contract revision. R8 is preserved as a historical revision and prior status. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this revision.
Prior document status (R8)
R8 — OWNER-SIGNED — 2026-12-25 — the single contract file. The Owner approved and signed the final R8 text on 2026-12-25, including the architect-approved N-21 addition verbatim; the SHA-256 of the signed R8 content is recorded by the Executive Manager in the delivery record of 2026-12-25, and the Owner's approval of this exact authorized copy is documented. R8 is the sole authorized contract revision. This revision does not authorize SG-2 execution. SG-2 execution = NOT AUTHORIZED.
Prior document status (R6)
R6 — OWNER-SIGNED — 2026-12-19 — the single contract file. The Owner approved and signed the final R6 text on 2026-12-19; the SHA-256 of the signed R6 content is recorded by the Executive Manager in the delivery record of 2026-12-19, and the Owner's approval of this exact authorized copy is documented. R6 is authorized for SG-0 only, subject to Section 0.9 item 10. SG-0 = BLOCKED; SG-1 = NOT OPEN.
Authorized copy path
custom-addons/account_balance_confirmation/docs/execute/CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md
Number of authorized copies
ONE. No second authorization document exists and no other file replaces this one
Execution state
R10 — OWNER-SIGNED — 2026-12-27 — sole authorized contract revision. SG-1 = CLOSED — ACCEPTED; SG-2 = INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 = PENDING INDEPENDENT EXECUTION DIRECTIVE; SG-4 = NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness = NOT DECLARED.
Prior execution state (R9)
R9 — OWNER-SIGNED — 2026-12-26 — sole authorized contract revision. SG-1 = CLOSED — ACCEPTED; SG-2 = INCOMPLETE — FINAL ACCEPTANCE DEFERRED; SG-3 = PENDING INDEPENDENT EXECUTION DIRECTIVE; SG-4 = NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness = NOT DECLARED.
Prior execution state (R8)
R8 — OWNER-SIGNED — 2026-12-25 — sole authorized contract revision. SG-2 = OPEN; SG-2 execution = NOT AUTHORIZED. SG-3 = NOT OPEN.
Prior execution state (R6)
AUTHORIZED FOR SG-0 — R6 SIGNED — 2026-12-19. Verification resumes at SG-0 only, under Sections 9.1.4, 9.1.5 and 0.9. SG-0 remains BLOCKED until the gate evidence is complete and the gate is accepted; SG-1 is NOT OPEN. No gate beyond SG-0 is open
Product acceptance
NOT DECLARED
Phase closure
NOT DECLARED
V3 release readiness
NOT DECLARED
V2 product acceptance
NOT DECLARED — unchanged by this contract
0.1 Approvals and signatures
Party
Statement
Date
Authority
Architect
Conditional architectural approval of this contract after the mandatory corrections; ratification of CR-01 to CR-05 within their constraints; approval of the SG-0 to SG-6 structure; conditional execution authorization
2026-12-16
ARCH-DECISION-V3-CONTRACT-APPROVAL-001, Sections 1 to 9
Architect — R4 amendment
ARCH-DECISION-V3-SG0-R4-001 — approves the R4 amendment C1 to C4; amendment approval only, not acceptance of SG-0 and not permission to open SG-1
2026-12-16
ARCH-DECISION-V3-SG0-R4-001
Architect — R5 amendment
ARCH-DECISION-V3-SG0-C5-002 — accepts the C5 diagnosis; authorizes an independent R5 amendment that fixes the SG-0 isolated test-run mode; amendment approval only, not acceptance of SG-0 and not permission to open SG-1
2026-12-17
ARCH-DECISION-V3-SG0-C5-002
Architect — R6 amendment
ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005 — approves the R6 change in principle and the atomic transition mechanism and approves the exact English R6 text of Section 5; amendment approval only, not acceptance of SG-0 and not permission to open SG-1
2026-12-19
ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005, Sections 5 and 7
Owner
The Owner approved and signed the final authorized revision (R3) of this contract
2026-12-16
Written Owner declaration on 2026-12-16, in the chat record of the task
Owner — R4 signature
The Owner approved and signed the final R4 revision of this contract; the SHA-256 of the signed R4 content is recorded by the Executive Manager in the delivery record of 2026-12-16 and the Owner approved this exact authorized copy
2026-12-16
Written Owner declaration on 2026-12-16, under ARCH-DECISION-V3-SG0-R4-001
Owner — R5 signature
The Owner approved and signed the final R5 revision of this contract (R5 — FINAL — AUTHORIZED); the SHA-256 of the signed R5 content is recorded by the Executive Manager in the delivery record of 2026-12-17 and the Owner approved this exact authorized copy
2026-12-17
Written Owner declaration on 2026-12-17, in the chat record of the task
Owner — R6 signature
The Owner approved and signed the final R6 revision of this contract (R6 — OWNER-SIGNED — 2026-12-19); the SHA-256 of the signed R6 content is recorded by the Executive Manager in the delivery record of 2026-12-19 and the Owner approved this exact authorized copy
2026-12-19
Written Owner declaration on 2026-12-19, in the chat record of the task, under ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005
Executive Manager
Issued the single authorized copy at the path above, computed and recorded the SHA-256 of the signed content
2026-12-16
AGENTS.md V2.1, Chapter 3 item 5 and Chapter 13 item 2
Executive Manager — R6
Issued the complete R6 contract, recorded the Owner signature declaration, computed and recorded the SHA-256 pair of the signed R6 content
2026-12-19
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5
Architect — R7 amendment
ARCHITECTURAL REVIEW — R7 — approves the exact English R7 contractual amendment text (Sections 1 to 8) and authorizes issuing the complete R7 contract for Owner signature without re-submitting the amendment content; amendment approval only, not acceptance of SG-0 and not permission to open SG-1
2026-12-20
ARCHITECTURAL REVIEW — R7
Owner — R7 signature
The Owner approved and signed the final R7 revision of this contract (R7 — OWNER-SIGNED — 2026-12-21); the SHA-256 of the signed R7 content is recorded by the Executive Manager in the delivery record of 2026-12-21 and the Owner approved this exact authorized copy
2026-12-21
Written Owner declaration on 2026-12-21, in the chat record of the task, under ARCHITECTURAL REVIEW — R7
Executive Manager — R7
Issued the complete merged R7 contract, recorded the Owner signature declaration, and verified the SHA-256 checksums of the signed R7 content
2026-12-21
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5
Architect — R8 amendment
CONDITIONAL ARCHITECTURAL APPROVAL — EXACT TEXT ACCEPTED — approves N-21 verbatim after N-20, limited to adding the G1 test file path and its registration; no redefinition of the eight tests or acceptance criteria; no second architectural review is required if R8 matches the approved text, with only version definition and status lines updated
Not stated in the supplied architectural decision
Conditional architectural approval supplied with the R8 request; exact N-21 text accepted
Owner — R8 signature
The Owner approved and signed the final R8 revision of this contract (R8 — OWNER-SIGNED — 2026-12-25), including the architect-approved N-21 addition verbatim, and approved this exact copy as the sole authorized version
2026-12-25
Written Owner signature declaration in the chat record of the task, dated 2026-12-25
Executive Manager — R8
Issued the complete R8 contract with the exact N-21 addition, recorded the Owner signature declaration, and computed the SHA-256 of the signed content
2026-12-25
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5
Architect — R9 conditional approval
CONDITIONAL ARCHITECTURAL APPROVAL — R9 CONTENT ACCEPTED — approves the R9 content and pre-approves only formal version, status, signature-date, and issuance-data updates without a second architectural review, provided the final text matches the approved R9 content verbatim and no other content, scope, or gate order is changed
Not stated in the supplied architectural decision
ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001
Owner — R9 signature
The Owner approved and signed the final R9 revision of this contract (R9 — OWNER-SIGNED — 2026-12-26), replaced the current authorized version with R9, and approved R8 as a preserved historical revision and prior status within R9
2026-12-26
Written Owner signature declaration in the chat record of the task, dated 2026-12-26
Executive Manager — R9
Issued the complete final R9 contract, recorded the Owner signature declaration and ARCH-DECISION-V3-SG2-R9-CONDITIONAL-APPROVAL-001, and computed the canonical and delivered-file SHA-256 values
2026-12-26
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5
Architect — R10 decision
APPROVED WITH MODIFICATIONS — R10 — approves N-22 to N-25 and the alternative Section 3.3.2, subject to issuance, consistency verification, Owner signature, and hash recording; no execution is authorized by the decision itself
Not stated in the supplied architectural decision
Supplied R10 architectural decision, SHA-256 3200e8367a19221d9a70b50a508b973650521ffd11382935b0fde98c4df19f64
Owner — R10 signature
The Owner approved and signed the final R10 revision of this contract (R10 — OWNER-SIGNED — 2026-12-27), replaced the current authorized version with R10, and approved R9 as a preserved historical revision and prior status within R10
2026-12-27
Written Owner signature declaration in the chat record of the task, dated 2026-12-27
Executive Manager — R10
Issued the complete final R10 contract, recorded the Owner signature declaration and the supplied R10 architectural decision, and computed the canonical and delivered-file SHA-256 values
2026-12-27
AGENTS.md V2.2, Chapter 3 item 5 and Chapter 15 Article 5
Execution authorization status
EFFECTIVE FOR SG-0 — R7 SIGNED — 2026-12-21
2026-12-21
R7 Section 7 and ARCHITECTURAL REVIEW — R7; SG-0 remains BLOCKED until the gate evidence is complete and the gate is accepted
Prior R6 execution authorization
EFFECTIVE FOR SG-0 — R6 SIGNED — 2026-12-19
2026-12-19
Section 10 of Section 0.9 and Section 7 of ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005; SG-0 remains BLOCKED until the gate evidence is complete and the gate is accepted
Final architectural closure
NOT DECLARED — deferred to a separate written decision after SG-6
—
Section 7 of the same decision
0.2 EXECUTION AUTHORIZATION — approved text, inserted verbatim

EXECUTION AUTHORIZATION Architectural Decision: ARCH-DECISION-V3-CONTRACT-APPROVAL-001 Contract: CONTRACT-V3-COMMERCIAL-UX-001 Target Version: 18.0.3.0.0 Approved Revision: Final Owner-Signed Revision The Architect hereby grants conditional execution authorization for V3-COMMERCIAL-UX-001. This authorization becomes effective automatically upon the simultaneous completion of the following conditions:

1. The Executive Manager issues the final contract at docs/execute/CONTRACT-V3-COMMERCIAL-UX-001-AUTHORIZED.md, incorporating all mandatory architectural corrections.

2. The Owner signs that exact final contract.

3. The SHA-256 checksum of the signed contract content is computed and recorded.

4. The Owner's approval of the exact authorized copy is documented. Upon satisfaction of all four conditions, execution is authorized to commence at SG-0. The authorization is strictly limited to the approved scope, file boundaries, frozen-core restrictions, acceptance criteria, and stage-gated execution procedure. The Owner and Executive Manager retain authority over internal gate acceptance and transitions. Any out-of-scope conflict or proposed boundary change must be referred to the Architect before implementation. Final architectural closure after SG-6 remains subject to a separate written architectural closure decision. This authorization does not constitute product acceptance, phase closure, release readiness, or approval of any unverified evidence. No execution may begin before the authorization conditions are fulfilled.

0.3 Status vocabulary — binding. The words PASS, FAIL, BLOCKED, UNVERIFIED, NOT DECLARED, CLOSED, AUTHORIZED have one meaning each in this contract and in every artefact produced under it. A statement that is not proven by delivered raw evidence carries UNVERIFIED, and no artefact under this contract raises UNVERIFIED to PASS.
0.4 Authorization preconditions — state after this issue. Both preconditions of the original clause are met: (a) the Architect accepted this contract by ARCH-DECISION-V3-CONTRACT-APPROVAL-001 on 2026-12-16 after the seven mandatory corrections; (b) the Owner signed the single authorized copy on 2026-12-16. There is one authorized contract file only, at the path in Section 0. No additional authorization file is created, and no third file of any name replaces it (AGENTS.md V2.1, Chapter 3 item 5 and Chapter 13 item 2).
0.5 Hashes. The Canonical SHA-256 of the signed content and the SHA-256 of the delivered file are both recorded by the Executive Manager in the delivery record of 2026-12-16 for the Owner-signed R4 text, as required by condition 3 of the authorization. A hash value is not written inside this file, because the value cannot contain its own result. The recorded pair is the reference for every later comparison.
0.6 Manager role limit. This contract does not accept, does not close, does not declare a release and does not decide architecture. Any conflict between this contract and AGENTS.md V2.1 is resolved in favour of AGENTS.md V2.1 and is escalated to the Owner before any execution step.
0.7 R4 amendment — ARCH-DECISION-V3-SG0-R4-001 (2026-12-16). The four SG-0 conflict decisions are applied in this revision:
• C1 V3-AC-06 (Section 2.2.1 and Section 8): the two existing QWeb templates report_balance_confirmation and report_balance_ar are retained with their identifiers and current report actions; only their appearance is updated; both share one data contract with no change to fields, values or template-selection logic; document language alone determines direction (English LTR, Arabic RTL) with mirrored margins and column order.
• C2 A-08 (Section 3.2 rows A-01 and A-08 and Section 3.5): visual structure and styling are made inside the A-04 report templates and the A-05 portal template only; no new CSS/SCSS file for the report or the portal, no asset bundle and no assets key in __manifest__.py; no change to pagination semantics and no rule that hides a mandatory field; the A-07 storefront scope is unaffected.
• C3 Sections 4.1.2–4.1.4 and P1-F: the execution reference is the direct extraction of the approved V2 archive 18.0.2.0.0, not P2 or P3 values; the four full fingerprints of Section 4.1.2 are fixed from the SG-0 inventory; the historical P2 result (25 matches, 6 differences against V2) remains in the audit record unchanged.
• C4 Section 9.1.4: SG-0-only authorization to set report.url to http://127.0.0.1:<http-port> in new isolated test rules, and a full rerun of the five groups (95/205/15/25/61 = 401) on the unmodified V2 extraction, with the first-attempt log retained and zero failures, zero errors, zero skips required in every group.
This decision approves the amendment only. It is not acceptance of SG-0 and not permission to open SG-1. It does not change the code, the tests or the production environment, and PROJECT_LIVE_STATE.md is not modified by it. R4 took effect on the Owner's signature of the final revision on 2026-12-16, the SHA-256 of the signed content is recorded in the Executive Manager delivery record of 2026-12-16, and the Owner approved this exact authorized copy; verification resumes at SG-0 only.

0.8 R5 amendment — ARCH-DECISION-V3-SG0-C5-002 (2026-12-17) — SG-0 isolated test-run mode. This amendment is issued under ARCH-DECISION-V3-SG0-C5-002, which accepts the C5 diagnosis and authorizes an independent contract amendment fixing the SG-0 test-run mode. It changes the test-run mode only. It changes no code, no test, no Frozen Core file, no archive, no container image and no wkhtmltopdf version, and PROJECT_LIVE_STATE.md is not modified by it. The eight mandatory elements of Section 7 of that decision are stated here as binding:
• C5-1 Test-run mode. The SG-0 baseline 401 test run is executed in a two-process isolated mode inside the same SG-0 test container: (a) a serving process runs Odoo with a live HTTP listener bound to 127.0.0.1 on a dedicated test port, serving only the isolated SG-0 test database; (b) a test process runs the five prior groups in full against that same isolated test database with --test-enable, with report.url set to the serving listener address. --stop-after-init is used in the test process only. The serving process stays up for the whole run and is stopped after it.
• C5-2 HTTP serving of the test database. The serving process serves the isolated test database's own asset bundles, so wkhtmltopdf inside the report tests fetches report assets from a listener that holds the same database. A 200 response on /web/login is not accepted as proof of serving validity; the pre-flight check of C5-5 is the proof.
• C5-3 Test-database isolation. The test database is a new isolated database built from the direct extraction of the approved V2 archive 18.0.2.0.0 and nothing else. The serving process binds to 127.0.0.1 only, runs on a dedicated port, and is pinned to the isolated database with a strict db-filter and no database list. No production database, no other database and no service outside the container is reachable or modified.
• C5-4 Actual commands. The gate artefact records the exact commands verbatim before the run: the serving process (odoo-bin -d <isolated-test-db> --http-port=<test-port> --http-interface=127.0.0.1 --db-filter='^<isolated-test-db>$' --no-database-list, started first, with its readiness checked) and the test process (odoo-bin -d <isolated-test-db> --stop-after-init --test-enable with the test tags of the five groups, and report.url = http://127.0.0.1:<test-port> set inside the isolated test database only per Section 9.1.4). The rendered commands, ports, database names, group tags and their sequence are recorded verbatim in the SG-0 gate artefact.
• C5-5 PDF asset validation plan (pre-flight, binding). Before the 401 run, the serving listener is proven to serve the isolated test database's report asset bundles by fetching the exact asset URLs observed in the captured C5 HTML (web.report_assets_pdf.min.css and web.report_assets_common.min.css of the test database) and requiring HTTP 200 with a non-empty body for each. A 404, an empty body or a connection failure before the run is a BLOCKED condition recorded as it stands. Inside the run, PDF success requires wkhtmltopdf exit 0 and a rendered report in the test logs; a produced PDF file with a non-zero exit code is not success.
• C5-6 Raw run evidence. Every run is logged raw and complete: the unmodified stdout and stderr of both processes are captured to timestamped log files, retained with their SHA-256, and attached to the SG-0 gate artefact together with the retained first-attempt log and the R4-attempt log of Section 9.1.4. No log replaces another. The settings (report.url before and after, ports, database name, process start and stop times) are recorded in the gate artefact.
• C5-7 Limits of this amendment. Nothing outside the test-run mode is changed: no Python file, no test file, no Frozen Core file, no manifest key, no archive, no container image, no wkhtmltopdf version, no production environment. No timeout is extended to hide a hang, no PDF test is bypassed or passed without evidence, and no baseline fingerprint of Section 4.1.2 is redefined. The V2 archive keeps SHA-256 c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29 at 1,768,291 bytes. PROJECT_LIVE_STATE.md is not modified by this amendment.
• C5-8 Success conditions of the 401 groups. All five groups are re-run in full on the unmodified V2 extraction: V1 (95), Full (205), P3 (15), P4 (25), Security (61). Required result: zero failed, zero errors, zero skipped in every group. A PASS is not declared when four groups succeed and one fails, and the gate is not accepted on the ground that the blocker was environmental rather than software. All acceptance rows of Section 5 of ARCH-DECISION-V3-SG0-C5-002 (V1, Full, P3, P4, Security, PDF, HTTP, environment and evidence, fingerprints) must hold before the SG-0 gate evidence is complete. SG-0 acceptance remains with the Owner and the Executive Manager under Section 10.3; SG-1 stays not open until then.
The SHA-256 pair for the signed R5 content is recorded by the Executive Manager in the delivery record of 2026-12-17; a hash value is not written inside this file, because the value cannot contain its own result. This decision approves the amendment only. It is not acceptance of SG-0 and not permission to open SG-1.

0.9 R6 amendment — ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005 (2026-12-19) — SG-0 reference extraction and atomic transition. The complete English contractual addition of R6 is inserted below verbatim from Section 5 of that decision; it is the only R6 addition, and no other R5 provision is changed by it. This amendment is Owner-signed as of 2026-12-19; it is not acceptance of SG-0 and not permission to open SG-1.
CONTRACT REVISION R6
SG-0 Reference Extraction and Atomic Transition Authorization
Project: account_balance_confirmation
Governing Contract: CONTRACT-V3-COMMERCIAL-UX-001
Previous Revision: R5
New Revision: R6
Architectural Decision: ARCH-DECISION-V3-SG0-R5-CLARIFICATION-005
Target Version: 18.0.3.0.0
1. Purpose and Scope
This revision authorizes a narrowly scoped alternative to the previously specified Writable Overlay mechanism for SG-0.
The purpose is to provide a writable test extraction while preserving the original V2 archive, the original extracted reference, the frozen baseline, and the approved Odoo addon loading path.
This authorization applies exclusively to the SG-0 environment.
It does not authorize changes to application source code, tests, frozen components, acceptance criteria, or subsequent execution gates.
2. Immutable Reference Identity
The authoritative V2 archive remains:
account_balance_confirmation-18.0.2.0.0.zip
Expected SHA-256:
c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29
Expected archive size:
1,768,291 bytes
Expected extracted file count:
75
The archive must be independently verified inside the execution environment before extraction.
Any mismatch shall immediately terminate the procedure.
3. Authorized Extraction Ownership
A new extraction owned by odoo:odoo (UID 100, GID 101) may be created in a temporary sibling directory under:
/tmp/v3_sg0_addons/
The new extraction must originate exclusively from the verified authoritative V2 archive.
All 75 extracted files must be SHA-256 verified against the preserved authoritative extraction inventory.
A complete 75/75 match is mandatory before any directory transition.
4. Original Reference Preservation
The existing root-owned extraction must not be deleted, overwritten, modified, or have its permissions changed.
The original extraction must remain available as a preserved reference after the transition.
Its complete content and ownership evidence must be retained.
5. Atomic Directory Exchange
The transition from the original extraction to the newly verified extraction shall use an atomic directory exchange operation, such as Linux renameat2 with RENAME_EXCHANGE, provided that the filesystem and execution environment demonstrably support it.
The exchange shall:
1. Preserve both directory trees.
2. Place the verified Odoo-owned extraction at the original approved addon path.
3. Preserve the original root-owned extraction at the staging path.
4. Avoid any deletion, overwrite, or intermediate empty target directory.
5. Be performed while the Odoo service is stopped.
6. Be followed by immediate verification of both directory trees, ownership, permissions, and paths.
If atomic exchange cannot be performed or independently verified, execution must stop.
No delete-and-recreate, direct overwrite, permission modification, symbolic-link substitution, alternative addon path, or unapproved mount operation may be used as a substitute.
6. Addon Loading Path Preservation
The approved addon path shall remain:
/tmp/v3_sg0_addons/account_balance_confirmation
The approved --addons-path configuration shall remain unchanged:
/usr/lib/python3/dist-packages/odoo/addons,/var/lib/odoo/.local/share/Odoo/addons/18.0,/mnt/extra-addons,/tmp/v3_sg0_addons
No alternate module loading path is authorized.
7. Evidence and Integrity Requirements
The execution evidence must include:
• Original archive SHA-256 and size verification.
• New extraction SHA-256 inventory.
• Complete 75/75 inventory comparison.
• Original extraction ownership and permission records.
• New extraction ownership and permission records.
• Atomic exchange command and exit status.
• Before-and-after directory identity and content verification.
• Proof of original reference preservation.
• Proof of unchanged addon loading configuration.
• Proof that application source, tests, frozen components, and historical evidence were not modified.
• SHA-256 fingerprints for all newly generated evidence files.
All previous SG-0 evidence and historical execution records must remain unchanged.
8. Execution Boundaries
This revision authorizes only the controlled extraction and reference transition described above.
It does not authorize:
• Modifying the V2 archive.
• Modifying frozen source files.
• Modifying test definitions.
• Changing test acceptance criteria.
• Changing database isolation requirements.
• Changing the approved two-process execution model.
• Modifying historical test results.
• Declaring any unverified test result as PASS.
• Opening SG-1 before formal SG-0 acceptance.
9. SG-0 Execution Sequence
Following satisfaction of all authorization conditions:
1. Verify the archive.
2. Extract into the temporary staging directory.
3. Verify all 75 files.
4. Verify ownership and permissions.
5. Perform the approved atomic directory exchange.
6. Verify both preserved directory trees.
7. Start the approved Odoo service process.
8. Complete the required C5-5 live verification.
9. Execute Full, P3, P4, and Security test groups in the contractual order.
10. Preserve all execution logs and evidence.
11. Submit the complete SG-0 evidence package for Owner and Executive Manager acceptance.
No later gate may be opened by this authorization alone.
10. Change Control and Effective Authorization
This revision supersedes R5 only with respect to the specific SG-0 extraction and reference-transition mechanism described herein.
All other R5 provisions remain unchanged.
This revision becomes effective only after:
1. The Executive Manager issues the complete R6 contract.
2. The Architect approves the final R6 text.
3. The Owner signs the exact R6 contract.
4. The SHA-256 checksum of the signed contract is computed and recorded.
5. The exact signed copy and its approval record are preserved.
No execution under this change may commence before all five conditions are satisfied.
11. Gate Status
Upon issuance of this revision:
• SG-0: BLOCKED — PENDING AUTHORIZATION AND EXECUTION.
• SG-1: NOT OPEN.
• Product Acceptance: NOT DECLARED.
• Phase Closure: NOT DECLARED.
• Commercial Release Readiness: NOT DECLARED.
END OF R6 SG-0 CHANGE CONTROL CLAUSE

CONTRACT REVISION R7
SG-0 Execution Deviation, Test Matrix Reconciliation, and Evidence Ratification
Project: account_balance_confirmation
Contract: CONTRACT-V3-COMMERCIAL-UX-001
Previous Revision: R6
New Revision: R7
Architectural Decision: ARCH-DECISION-V3-SG0-R6-ADJUDICATION-001
Target Version: 18.0.3.0.0
1. Purpose
This revision clarifies the SG-0 acceptance criteria, reconciles the historical test baseline with the executed test groups, and establishes the required treatment of the documented service-stop procedural deviation.
This revision does not authorize application source changes, test modifications, frozen-core changes, or any subsequent execution gate.
For the SG-0 baseline only, this revision supersedes the conflicting test-group count, re-run, and gate-exit formulations in R6 Sections 0.8 (C5-8), 9.1.4, and 10.3, including references to 61 Security tests, five groups re-run in full, and a live 401-test run. All other R6 provisions remain unchanged except as expressly stated herein.
2. Atomic Exchange — Recorded Procedural Deviation
The R6 atomic directory exchange is recognized as technically evidenced, subject to the submitted evidence of:
• Successful atomic exchange operation.
• Preservation of both directory trees.
• Complete 75/75 extraction inventory verification.
• Correct ownership and permissions.
• Unchanged approved addon loading path.
• Preservation of the original root-owned extraction.
The exchange was performed while the Odoo service remained running, contrary to R6 Section 5.
This fact shall remain explicitly recorded as a procedural deviation.
Technical integrity evidence shall not be represented as proof that the service-stop requirement was satisfied.
No retroactive claim of full procedural compliance is permitted.
Acceptance of this deviation is limited to the documented R6 SG-0 execution and is not a general waiver or exemption from the requirement to stop the Odoo service in any future operation, transition, exchange, rollback, or replacement.
The Owner and Executive Manager must explicitly acknowledge and accept the documented deviation before SG-0 acceptance.
No further directory exchange, rollback, or replacement is authorized by this clause.
3. Reconciled Test Matrix
The following execution results are recognized as distinct reporting groups, with overlapping test membership explicitly disclosed:
Test Group
Recognized Count
Required Result
Full
205
205/205 PASS
P3
15
15/15 PASS
P4
25
25/25 PASS
Security
40
40/40 PASS
V1
Historical baseline of 95
95/95 PASS
The Security group consists of the following classes:
• TestD01Model
• TestD01Portal
• TestG13Security
• TestPdfAccessModel
• TestPdfAccessPortal
The contractual Security count is corrected from 61 to 40 for this SG-0 baseline.
The Full, P3, P4, and Security groups may contain overlapping test classes.
Their counts shall not be interpreted as mutually exclusive test populations.
The group counts are overlapping reporting counts. Their arithmetic sum, including the historical V1 baseline, is not the total number of independent tests and shall not be used as such. No test shall be counted twice as an independent test.
For every executed group, the required result remains zero failed, zero errors, and zero skipped. Recognition of the counts in this Section does not relax that requirement.
4. V1 Historical Baseline
The historical V1 result of 95/95 PASS, dated 2026-12-17, is retained as the accepted historical baseline.
The preserved raw execution log remains the authoritative evidence.
The presence of all twelve V1 test classes within the R6 Full 205 execution provides additional regression coverage evidence.
It does not constitute a separate V1 execution.
The presence of V1 test classes within the Full group shall not be described as a separate or independent V1 group execution.
Retention of the historical V1 result does not require or constitute a new V1 execution.
No new V1 execution is required solely to reproduce the retained historical result.
5. Evidence Manifest Correction
All newly submitted evidence manifests shall:
• List the SHA-256 checksums of all evidence files except the manifest itself.
• Exclude self-referential checksum entries.
• Record the final manifest checksum in a separate integrity record.
• Preserve all historical evidence files without modification.
• Include an independent verification report.
The existing manifest defect shall remain documented and shall not be silently rewritten.
6. Acceptance Conditions
Before SG-0 can be submitted for formal acceptance, the Executive Manager shall provide:
1. The complete R6 execution evidence package.
2. The corrected test matrix and class mapping.
3. The preserved V1 historical evidence.
4. The explicit service-stop procedural deviation record.
5. The corrected evidence manifest.
6. The independent integrity verification report.
7. Documented verification by the Executive Manager and the Owner that the Frozen Source and Frozen Tests have not been modified and that historical evidence remains unchanged. Submission of a declaration alone is not sufficient for acceptance of the evidence.
7. Change Control
This revision shall become effective only after:
1. The Executive Manager issues the complete R7 contract.
2. The Architect approves the exact final R7 text.
3. The Owner signs that exact contract.
4. The SHA-256 checksum is computed and recorded.
5. The signed contract and approval record are preserved.
8. Gate Status
Until all applicable requirements are satisfied and the Owner and Executive Manager formally accept the complete SG-0 evidence package:
• SG-0: BLOCKED.
• SG-1: NOT OPEN.
• Product Acceptance: NOT DECLARED.
• Phase Closure: NOT DECLARED.
• Commercial Release Readiness: NOT DECLARED.
END OF R7 ARCHITECTURAL AMENDMENT

1. Change definition and rationale
1.1 Definition of the change. V3.0 is a controlled change that raises the commercial presentation, the document experience and the accountant workflow of the module, and it changes nothing in the accounting core, the security core or the data model of the balance confirmation.
1.2 What V3 is not. V3 is not an extension of V2-P4. It is not a reopening of P1, P2, P3 or P4. It is not a new accounting feature. It is not a redesign of the balance engine, the matching logic, the token mechanism or the portal access control.
1.3 Rationale. The module is functionally and accounting-wise stable and its V2 release identity is frozen. Its commercial-facing surface — store page, PDF reports, portal card, accountant entry points and documentation — does not yet present that stability to a buyer, to an accountant or to an auditor.
1.4 Separation rule. Every modification under this contract is classified as VISUAL, DOCUMENTATION, or CONTROLLED BACKEND EXTENSION. The three classes are delivered in separate change sets and are never mixed inside one file change. A VISUAL change never alters a computed value, a matching result, an amount, a state or a permission.
1.5 Boundaries fixed by the scope decision and restated here as binding. Frozen Core is not expanded. No UX improvement becomes an accounting redesign. Every backend modification carries its own independent test set. Every new, modified and deleted file is declared before execution and reported at delivery.
1.6 Conflict declaration — required before Stage 2. The Executor must deliver a written statement of every conflict found between the current UX requirements and the V2 structure, with the file and line of each conflict. No conflict is silently resolved by the Executor. A conflict without a governing rule in this contract is a BLOCKED item and stops the stage.

2. Detailed scope of the four packages
2.1 UX-1 — Storefront & Brand Identity (final acceptance deferred until after UX-2 and UX-3)
2.1.1 The current SG-2 implementation of static/description/index.html is preserved as a temporary structural foundation. The final full replacement and completion of the bilingual storefront are deferred until after SG-3 (UX-2) and SG-4 (UX-3). No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized by this clause.
2.1.2 The final page contains, in both English and Arabic, the seven sections below, in this order when the deferred UX-1 work is performed. Feature IDs, Disclosure IDs, Acceptance Criteria IDs, and other internal traceability identifiers shall remain in the internal contract, documentation, and acceptance evidence and shall not be rendered as customer-facing technical or audit codes. Hiding those identifiers shall not remove any function, Feature ID, Disclosure ID, or acceptance criterion.
Order
Section
Mandatory content
1
Hero
Product name, one-sentence value statement, primary action, version 18.0.3.0.0
2
Features grid
One card per existing product capability, with internal traceability to the feature ID in Section 11 preserved in internal documentation and acceptance evidence; no internal Feature ID is displayed to the customer
3
Workflow steps 1–4
Four numbered steps describing the existing workflow from creation to confirmation
4
Screenshot gallery
Only captures listed in the screenshot register of Section 12
5
Requirements table
Odoo version, module dependencies, supported languages, licence identity as in Section 11
6
FAQ
At least eight questions, each answered by an existing product behaviour
7
Known limitations disclosure
The approved known-limitations content of Section 11, with LIM-A, L-2 / IDR-11, L-3 and L-5 and all other Disclosure IDs preserved in internal documentation and acceptance evidence; customer-facing content uses understandable commercial wording without displaying internal identifiers
2.1.3 The page is self-contained. It loads no script, style, font or image from a network location.
2.1.4 The module technical identity, the author metadata and the licence identity are not changed.
2.1.5 No description file is added to the data key of __manifest__.py.
2.1.6 Final UX-1 acceptance shall occur only after UX-2 and UX-3 and shall include customer-value, usability, and commercial review in addition to technical conformance. Live verification within Odoo and preservation of all internal traceability and acceptance evidence are mandatory.
2.2 UX-2 — PDF & Portal Experience (priority P2)
2.2.1 The two existing QWeb PDF report templates report_balance_confirmation and report_balance_ar are retained with their identifiers and their current report actions. Only their appearance is updated. Both templates share one data contract, with no change to fields, values or template-selection logic. Document language alone determines direction: the English document is LTR and the Arabic document is RTL, with mirrored margins and mirrored column order. Evidence is V3-T-PDF-01 and V3-T-PDF-02.
2.2.2 The customer data block and the company approval block are separated into two visually distinct sections.
2.2.3 The matching result is stated as Matching or Not Matching in text, with a visual marker in addition to colour.
2.2.4 The signature and stamp areas are present and labelled, and their field content is unchanged.
2.2.5 The portal summary card is reorganised for legibility. Its data contract is unchanged.
2.2.6 Permitted inside UX-2: visual order, spacing, colour, borders, typography, sectioning, direction and language-specific arrangement.
2.2.7 Forbidden inside UX-2: redefining the meaning of any field or of any accounting result; changing the balance engine; changing the amount-in-words rendering; changing the signature field list; changing the matching or objection logic; changing token verification; changing portal permissions; modifying any controller.
2.2.8 The Amount in Words freeze is a freeze of the produced text value, not of the markup around it. For an identical record, the amount_in_words string output of V3 is identical, character for character, to the V2 output for that record. Updating the HTML and CSS tags, wrappers, classes and formatting that surround the output inside the report templates of A-04 is permitted, and that surrounding markup is not part of the frozen value. The rendering of the string itself, including its wording, its numeral form, its currency wording and its punctuation, is not changed. The implementation that produces the string is not modified.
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
2.3.1 One contextual action named exactly Create Balance Confirmation is added on res.partner.
2.3.2 Two computed read-only fields are added on res.partner: last_confirmation_date and last_confirmed_balance, with the one declared technical companion field of Section 6.3.
2.3.3 The five submenus of Section 2.3.4 are added.
2.3.4 The existing Smart Button is unchanged: same name, same position, same behaviour, same displayed count, no state detail added inside it. The two new fields are separate from it and are not placed inside it.
2.3.5 UX-3 is the only package that adds backend behaviour. It carries its own independent test set in Section 9, groups G4, G5, G6 and G8.
2.3.6 UX-3 adds no new model, no new database table, no new stored column, no new scheduled action, no new controller and no new route.
2.4 UX-4 — Commercial Documentation (priority P4)
2.4.1 The commercial documentation set is the ten files below, with the exact paths stated. The set is closed. A document outside this table is not created, not modified and not delivered as part of the commercial documentation of V3.
ID
File — exact path
Language
Origin
Covers
D-01
docs/commercial/en/USER_GUIDE_EN.md
English
Created in V3
End-user workflow of the four packages
D-02
docs/commercial/ar/USER_GUIDE_AR.md
Arabic
Created in V3
End-user workflow of the four packages
D-03
docs/commercial/en/INSTALLATION_AND_CONFIGURATION_EN.md
English
Created in V3
Install, upgrade, permissions, cron, configuration
D-04
docs/commercial/ar/INSTALLATION_AND_CONFIGURATION_AR.md
Arabic
Created in V3
Install, upgrade, permissions, cron, configuration
D-05
docs/commercial/en/LISTING_EN.md
English
Created in V3
Commercial listing text
D-06
docs/commercial/ar/LISTING_AR.md
Arabic
Created in V3
Commercial listing text
D-07
docs/commercial/en/KNOWN_LIMITATIONS_EN.md
English
Created in V3
The disclosures of Section 11.1
D-08
docs/commercial/ar/KNOWN_LIMITATIONS_AR.md
Arabic
Created in V3
The disclosures of Section 11.1
D-09
docs/commercial/GLOSSARY_BILINGUAL.md
English and Arabic
Created in V3
The fixed terminology of Section 5.9
D-10
docs/screenshots/capture-register.md
English
Created in V3, inside the release tree per Section 3.4.1
Every capture of Section 12 with path, version, viewport and checksum
2.4.1.1 Origin rule. D-01 to D-09 are created in V3 at the paths above. Where V2 already carries a document of the same class at a different path, that V2 file is not modified and not deleted: the V3 file at the declared path is the governing commercial document, and the change set records the V2 path as superseded by the declared path. A V2 documentation file is never edited in place.
2.4.1.2 Count rule. The set is eight commercial document files — four classes, each in two languages, D-01 to D-08 — plus the bilingual glossary D-09 and the capture register D-10. The count is stated here so that it can be checked against the delivered files without interpretation.
2.4.2 Every file of the set carries the version string 18.0.3.0.0 and the contract number. The Arabic and the English file of one class carry the same section set, the same numbers, the same claims and the same disclosures.
2.4.3 The legal licence identity and the text of the LICENSE file are not changed. Any legal change requires a separate written Owner approval and is outside this contract.
2.4.4 No known limitation is rewritten as resolved unless a technical change, a test and an independent ratification all exist for it. The disclosure set used by D-07 and D-08 is exactly the set of Section 11.1, and no document introduces a disclosure outside it.

3. Files permitted for modification
3.0 Deferred SG-2 boundary. SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED. Its current implementation is preserved as a temporary structural foundation. No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized. Following the closed SG-0 baseline, the revised gate sequence is SG-1 → SG-3 (UX-2) → SG-4 (UX-3) → Final SG-2 Acceptance (UX-1) → SG-5 (UX-4) → SG-6 (Regression & Release). The final UX-1 write-set and live evidence shall be completed only after UX-2 and UX-3. All files and boundaries in Sections 3.2 and 3.3 remain in force except as expressly stated in this Section 3.
3.1 Rule of enumeration. A file that is not listed in Section 3.2 or Section 3.3 is not modified. A file that is listed is modified only inside the boundary stated for it.
3.2 Existing files permitted for modification — exhaustive list
ID
File
Permitted change
Boundary
A-01
__manifest__.py
Version string to 18.0.3.0.0; append-only registration of the new view, action and test files of Section 3.3
No other key changed. license, author, name, depends and external_dependencies are unchanged. No asset bundle and no assets key is added (C2). static/description/ files are not added to data
A-02
models/__init__.py
Append-only import of models/res_partner.py
Exactly one added line. No other line added, removed or reordered
A-03
tests/__init__.py
Append-only imports of the new V3 test modules
Only added import lines. No other line added, removed or reordered
A-04
The V2 QWeb report template XML files of the balance confirmation PDF report — report_balance_confirmation and report_balance_ar
Markup and style only, per Section 2.2 and arm C1 of ARCH-DECISION-V3-SG0-R4-001
The set of these files is enumerated in the Stage 1 inventory. The two templates keep their identifiers, current report actions, one unchanged data contract and template-selection logic. No controller, no report model, no data field added or removed
A-05
The V2 portal template XML file of the balance confirmation summary card
Layout and style only, per Section 2.2.5
Enumerated in the Stage 1 inventory. No route, no token field, no permission statement
A-06
static/description/index.html
Full replacement
Section 2.1
A-07
Files under static/description/ — CSS, images, fonts, bilingual content files
Creation and replacement
Local assets only. No real customer data. No competitor asset. A-07 storefront scope is unaffected by A-08
A-08
Report and portal styling — no separate stylesheet file
Visual structure and styling edits inside the two report templates of A-04 and the portal summary card template of A-05 only
No new CSS/SCSS file for the report or the portal; no asset bundle and no assets key in __manifest__.py; no change to pagination semantics; no rule that hides a mandatory field
3.3 New files permitted — exhaustive list
3.3.0 Registration rule. Every row below carries its manifest registration, its import, its covering test and its fingerprint obligation. A file delivered without its stated registration, import or covering test is not accepted at its gate. A new file is never added at run time: the row is written before the file is created, and a change of path requires a contract amendment before the file is created.
ID
File
Purpose
Manifest / import
Covering test
Fingerprint in Change Set
N-01
models/res_partner.py
The two computed fields of Section 6 and their one companion field
Manifest: not registered. Import: yes, through A-02 models/__init__.py
V3-T-FLD-01 to 12; V3-T-ACT-01 to 08
Required
N-02
views/res_partner_v3_views.xml
The inherited partner form view, the contextual action, the action binding
Manifest data: registered in A-01. Import: not applicable
V3-T-ACT-01, V3-T-ACT-02, V3-T-FLD-01
Required
N-03
views/balance_confirmation_menu_v3.xml
The five submenus of Section 7.4
Manifest data: registered in A-01. Import: not applicable
V3-T-MNU-01, V3-T-MNU-02
Required
N-04
tests/test_v3_partner_action.py
Group G4
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G4, 8 tests
Required
N-05
tests/test_v3_partner_fields.py
Group G5
Manifest: not registered. Import: yes, through A-03
Group G5, 12 tests
Required
N-06
tests/test_v3_menus_permissions.py
Group G6
Manifest: not registered. Import: yes, through A-03
Group G6, 8 tests
Required
N-07
tests/test_v3_security.py
Group G8
Manifest: not registered. Import: yes, through A-03
Group G8, 6 tests
Required
N-08
docs/execute/CHANGE_SET_V3-COMMERCIAL-UX-001.md
The declared change set, delivered before execution per Section 1.5, and the gate acceptance record of Section 10.3.4
Manifest: not registered. Import: not applicable
Audited under Section 14.2; no unit test applies
Required
N-09
docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md
The single evidence bundle of Section 14
Manifest: not registered. Import: not applicable
Audited under Section 14.2; no unit test applies
Required
N-10
New original icon and image files under static/description/ only
The new original icons and images of the storefront and the documentation gallery. Every such file is created strictly under static/description/. Adding any of them, or any other description file, to the data key of __manifest__.py is forbidden. No real customer data and no competitor asset is placed in any of them
Manifest data: NOT registered and forbidden. Import: not applicable
V3-T-SF-01 to 08 (including V3-T-SF-04, which proves the data key holds no description file)
Required
N-11
docs/commercial/en/USER_GUIDE_EN.md — D-01
Commercial User Guide, English
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-02
Required
N-12
docs/commercial/ar/USER_GUIDE_AR.md — D-02
Commercial User Guide, Arabic
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-02
Required
N-13
docs/commercial/en/INSTALLATION_AND_CONFIGURATION_EN.md — D-03
Commercial Installation and Configuration, English
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-02
Required
N-14
docs/commercial/ar/INSTALLATION_AND_CONFIGURATION_AR.md — D-04
Commercial Installation and Configuration, Arabic
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-02
Required
N-15
docs/commercial/en/LISTING_EN.md — D-05
Commercial listing, English
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-03
Required
N-16
docs/commercial/ar/LISTING_AR.md — D-06
Commercial listing, Arabic
Manifest: not registered. Import: not applicable
V3-T-DOC-01, V3-T-DOC-03
Required
N-17
docs/commercial/en/KNOWN_LIMITATIONS_EN.md — D-07
Known limitations and disclosures, English
Manifest: not registered. Import: not applicable
V3-T-DOC-04, V3-T-DOC-05
Required
N-18
docs/commercial/ar/KNOWN_LIMITATIONS_AR.md — D-08
Known limitations and disclosures, Arabic
Manifest: not registered. Import: not applicable
V3-T-DOC-04, V3-T-DOC-05
Required
N-19
docs/commercial/GLOSSARY_BILINGUAL.md — D-09
The fixed bilingual terminology of Section 5.9
Manifest: not registered. Import: not applicable
V3-T-DOC-02
Required
N-20
docs/screenshots/capture-register.md — D-10
The capture register of Section 12, inside the release tree per Section 3.4.1
Manifest: not registered. Import: not applicable
V3-T-DOC-01; the capture audit of Section 12.1.5
Required
N-21
tests/test_g1_storefront_foundation.py
Group G1
Manifest: not registered. Import: yes, through A-03 tests/__init__.py
Group G1, 8 tests — V3-T-SF-01 to V3-T-SF-08; each test mapped to its corresponding existing acceptance criterion V3-AC-01 to V3-AC-05
Required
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
3.3.1 Documentation registration statement. The D-01 to D-10 files are commercial documents. They are not loaded by Odoo, they are not registered in the data key of __manifest__.py, and they carry no import. Each of them carries a covering documentation test in group G7 and a recorded fingerprint in the change set. This statement is the per-file registration match required by ARCH-R2-07.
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
3.4 Files that are created outside the module tree — the V3 archive, its RELEASE_MANIFEST and its package SHA256SUMS. Their exact paths are declared in the Stage 1 inventory and are not inside the module source tree.
3.4.1 The capture register docs/screenshots/capture-register.md and the approved captures are part of the 18.0.3.0.0 commercial release tree, as they were in V2. They are not created outside the module tree. The same files are copied unchanged into the output folder for delivery, and the two copies must be byte-identical, with the SHA-256 of each recorded in the evidence bundle.
3.4.2 The documentation set D-01 to D-09 of Section 2.4.1 is stored inside the 18.0.3.0.0 commercial release tree at the exact paths of that table. Those paths are fixed here and are not left to the Stage 1 inventory.
3.5 Stage 1 inventory — mandatory, before the first edit. The Executor delivers one file listing, with the SHA-256 of each, of:
1 all files of the extracted baseline archive, without exception; 2 the exact set that instantiates rows A-04 and A-05 (A-08 creates no file; it permits styling inside those templates only); 3 the fingerprint of security/ir.model.access.csv computed from the extracted archive; 4 the fingerprints of every Frozen Core file; 5 the fingerprints of the 31 P1-F files; 6 the original fingerprints of models/__init__.py and tests/__init__.py, before any edit; 7 the fingerprints of the PDF and portal files that will be modified; 8 the fingerprint of controllers/portal.py; 9 the styles used by the report templates and by the portal template, including any inline <style> block or inline style (A-08: no separate CSS/SCSS file is created); 10 the XML ID of every group referenced by the new action and the new menus; 11 the technical name of the balance confirmation model and of its state selection keys; 12 the technical name of the partner form view and of the partner list view.
3.5.1 The inventory also carries the menu state register of Section 7.4.2, one row per menu, with its five mandatory columns.
3.5.2 The fingerprint computed from the direct extraction of the approved archive is the final comparison reference. A fingerprint copied from a working copy, from a previous phase record or from a live database is not accepted as the reference. An unexplained difference is BLOCKED. Two rows are excepted and handled as stated: A-02 and A-03, whose difference is the authorized added import lines, recorded with the before and after pair.
3.5.3 No edit happens before the Owner / Executive Manager has accepted this inventory at the SG-0 gate. The Executor never redefines or replaces the baseline fingerprint.

4. Files and scopes forbidden
4.1 Frozen core — absolute
4.1.1 The following is forbidden in every stage, without exception:
• Any change to a core accounting model and its current fields.
• Any change to the balance computation engine from posted journal entries.
• Any change to a uniqueness rule or a database constraint.
• Any change to batch creation and idempotency.
• Any change to cron, scheduling and the batch creation mechanism.
• Any change to signature and objection logic.
• Any change to portal security controls and token verification.
• Any change to base access-right rules.
4.1.2 Frozen fingerprints of the R4 execution baseline. The execution reference is the direct extraction from the approved V2 archive 18.0.2.0.0, not values from P2 or P3 (C3). The four values below are fixed from the SG-0 inventory; the cron, model and controller values that match the archive remain unchanged. A mismatch against any row of this table is a BLOCKED condition and stops the stage.
File
SHA-256
Source
models/__init__.py
5bf4f127fb1531850ea041a52c368261999e5d776b4a77bc712d9e0acb08237d
Direct extraction from the approved V2 archive 18.0.2.0.0 — SG-0 inventory; fixed by ARCH-DECISION-V3-SG0-R4-001
tests/__init__.py
752f3f60282a4b83cb4a57885a99eaba8c63303e98f9803d83a7617b44f1a038
Direct extraction from the approved V2 archive 18.0.2.0.0 — SG-0 inventory; fixed by ARCH-DECISION-V3-SG0-R4-001
security/account_balance_confirmation_security.xml
60ebe070fd0504c983615c58a4eaa7036f94ea0bb3261b1258e6d3e5bdab7eb7
Direct extraction from the approved V2 archive 18.0.2.0.0 — SG-0 inventory; fixed by ARCH-DECISION-V3-SG0-R4-001
security/ir.model.access.csv
631a1137f25abfea838f6d19928c669614bbf3187769c6a0279bc927c78fe86f
Direct extraction from the approved V2 archive 18.0.2.0.0 — SG-0 inventory; fixed by ARCH-DECISION-V3-SG0-R4-001
data/ir_cron_balance_confirmation_schedule.xml
B4F085223AA1C7E91865F69DB1995AA4C8EB3A1330705E13A7EECA32C585B6EC
P3-L01-VERIFICATION-ADDENDUM-001
models/account_balance_confirmation.py
BB3780418631AD3C406E81B01721A92631FAFF179DBB25F69CC042B530ED556A
ARCH-DECISION-V2-P3-CLOSURE-REVIEW-001, proven by the P2 bundle Section 2.1
controllers/portal.py
Fingerprint computed at Stage 1 from the extracted baseline and recorded in the inventory; must match at every gate
PROJECT_LIVE_STATE.md Section 4, P3-01 path — frozen
The 31 frozen P1-F files
All 31 are compared to the direct extraction from the approved V2 archive at SG-0; at later gates byte-for-byte identity is mandatory except for the changes authorized in A-01 to A-05 at their gate, with a documented diff and a before/after fingerprint pair (Section 4.1.2.1)
Direct extraction from the approved V2 archive 18.0.2.0.0 — SG-0 inventory. The historical P2 result (25 MATCH / 6 MISMATCH against V2) remains in the audit record unchanged
4.1.2.1 P1-F 31-file comparison — binding (C3). All 31 P1-F files are compared with the direct extraction of the approved V2 archive in SG-0. At later gates byte-for-byte identity remains mandatory, except for the changes originally specified in A-01 to A-05 at their gate, each with a documented diff and a before/after fingerprint pair; the A-02/A-03 exception is limited to the added import lines. The historical P2 result (25 matches and 6 differences against V2) remains in the audit record as it stands, without attributing differences to P3 or P4 without evidence. Any difference outside the authorized scope keeps the gate BLOCKED.
4.1.3 Two rows of Section 4.1.2 are modified by Section 3.2 — A-02 models/__init__.py and A-03 tests/__init__.py. This is an ADDITIVE REGISTRATION EXCEPTION of the same kind as D-02 in V2-P3. It authorizes added import lines only. The full-file fingerprint of those two files therefore differs from Section 4.1.2 at delivery, and the delivery must show the diff with exactly the added lines and a before/after hash pair for each. In later gates every other file in Section 4.1.2 must match byte for byte, except for the changes originally specified in A-01 to A-05 at their gate, each with a documented diff and a before/after fingerprint pair (C3).
4.1.4 The security/ir.model.access.csv fingerprint approved for R4 is the value derived from the direct extraction of the approved V2 archive 18.0.2.0.0: 631a1137f25abfea838f6d19928c669614bbf3187769c6a0279bc927c78fe86f. It supersedes the R3 conditional value that came from the P3 addendum. The reference is the direct archive extraction, not a P2 or P3 value; a mismatch against 631a1137f25abfea838f6d19928c669614bbf3187769c6a0279bc927c78fe86f is BLOCKED.
4.1.5 The Executor does not redefine a baseline fingerprint and does not replace it with a fingerprint taken from a working copy, from a live database or from a previous phase record.
4.2 Forbidden files — absolute
File or scope
Rule
controllers/portal.py and every controller
NO MODIFICATION — any change is BLOCKED
security/account_balance_confirmation_security.xml
NO MODIFICATION
security/ir.model.access.csv
NO MODIFICATION — no new ACL row, no widened right
data/ir_cron_balance_confirmation_schedule.xml
NO MODIFICATION
models/account_balance_confirmation.py
NO MODIFICATION
models/balance_confirmation_schedule.py
NO MODIFICATION — the D-01 transaction handlers are closed
The report model, the report render logic and the amount-in-words implementation
NO MODIFICATION
LICENSE and the licence identity
NO MODIFICATION — legal change needs a separate Owner approval
Any approved contract in docs/execute/
NO MODIFICATION, NO DELETION
PROJECT_LIVE_STATE.md
NOT MODIFIED BY THIS CONTRACT. It is updated only after a written architectural decision or written Owner approval, per its own Section 8
The V2 archive account_balance_confirmation-18.0.2.0.0.zip
NO MODIFICATION, NO REBUILD, NO REPLACEMENT, NO DELETION
The V2 RELEASE_MANIFEST, the V2 package SHA256SUMS and the V2 captures
NO MODIFICATION
The retired archive identity bb9dab68...
FORBIDDEN as a reference to any final release
A new model, a new table, a new stored column, a new cron, a new route, a new controller, a new sudo() call in new code
FORBIDDEN
A new state value on the balance confirmation model
FORBIDDEN
Any file belonging to another module
FORBIDDEN

5. Arabic and English design specifications
5.1 Language of record. Every delivered page, report, card and document exists in English and in Arabic. English is the source layout. Arabic is not a machine translation of the English layout.
5.2 Direction. English renders LTR with left-aligned body text. Arabic renders RTL with right-aligned body text, mirrored margins, mirrored column order in every table, mirrored progress and step order in the workflow section, and correct bidirectional handling of Latin codes, amounts and references inside Arabic text.
5.3 Numerals and amounts. No template, stylesheet or script reformats a number. The amount, the decimal separator, the thousands separator and the currency symbol are produced by the rendering engine and are passed through unchanged. A currency is always shown with its symbol or its ISO code; a currency is never implied.
5.4 Typography. One type family for Latin and one for Arabic. Fonts are local files under static/description/ for the storefront. The report uses a locally served font. No font is fetched from a network origin.
5.5 Colour and contrast. Body text contrast against its background is at least 4.5:1. No meaning is carried by colour alone; every state colour is accompanied by text or a shape.
5.6 Layout and breakpoints. The storefront and the portal card are verified at 360, 768, 1024 and 1440 CSS pixels wide, in both languages, with no horizontal scroll at 360 px and no overlapping element at any of the four widths.
5.7 Structure and accessibility. Each page uses semantic landmarks header, main, section, footer; one h1 per page; heading levels in order; alt text on every image; visible keyboard focus; every interactive target at least 44 by 44 CSS pixels on the portal card.
5.8 Bilingual parity. The English and the Arabic versions carry the same sections, the same claims, the same numbers, the same disclosures and the same version string. A claim present in one language and absent in the other is a FAIL.
5.9 Terminology. The accounting terms keep the meaning they have in V2. A term is translated, not reinterpreted. The words Matching, Not Matching, Confirmed, Disputed, Snapshot, Live balance keep one fixed translation each, recorded in the bilingual glossary delivered with the documentation.
5.10 Identity independence. No competitor text, image, logo, trade name, layout asset, code or claim is copied. Every asset carries an origin statement signed by the Executor. All icons, illustrations, photographs and texts are original or licensed to the Owner, with the licence recorded in the screenshot register.
5.11 Report-specific specification. A4 portrait and the measurable requirements of Section 2.2.9 are binding. A repeated header block carries the company identity and logo once per page; a repeated footer carries existing contact details and the page number as n / total. The customer data block is before the company approval block. The result banner is directly above the signature area. The signature area and stamp area are labelled boxes in the fixed-height grid of Section 2.2.9. No section break that orphans a table header from its first row.

6. The two partner fields and their computation rules
6.1 Field definitions
Field
Type
Attributes
Storage
Placement
last_confirmation_date
Date
Computed, Readonly
Not stored
Partner form only, in the accounting block of the form
last_confirmed_balance
Monetary
Computed, Readonly, with currency field last_confirmed_balance_currency_id
Not stored
Partner form only, directly after the date field
last_confirmed_balance_currency_id
Many2one res.currency
Computed, Readonly
Not stored
Invisible on the form; it carries the currency of the displayed balance
6.2 Manual edit is forbidden. Both displayed fields are read-only in the view and read-only in the model. No write() path exists for them.
6.2.1 The prohibition is proven at the server level, not at the view level. The test performs a direct ORM write on the model for each of the three fields and asserts that the write raises an error and that the stored data is unchanged before and after. A view readonly attribute alone is not accepted as proof, because a view attribute does not prevent a server-level write.
6.2.2 The same direct ORM test also asserts that no create() and no unlink() path accepts a value for these fields, and that the fields are not present as columns in the database schema.
6.3 The companion currency field. A Monetary field requires a currency source. The partner currency_id is not a valid source because it is empty on most partners and is a commercial-property field, not an accounting one. The field last_confirmed_balance_currency_id is therefore declared as a technical companion of last_confirmed_balance and is authorized by Section 4.3 of ARCH-DECISION-V3-SCOPE-001, which requires the currency of the balance to be defined clearly. It is not an accounting field, it stores nothing and it is not displayed. It was ratified conditionally as CR-01 in Annex A by ARCH-DECISION-V3-CONTRACT-APPROVAL-001 Section 2.
6.4 The computation rule — binding
6.4.1 The two fields are computed from exactly one source record.
6.4.2 The candidate set is: records of the balance confirmation model whose partner is this partner, whose state equals confirmed exactly, and whose company_id equals env.company.id.
6.4.3 The company filter is explicit in the domain. It is never left to a default or to a record rule alone.
6.4.4 The selection order is confirmation_date DESC, id DESC. The first record of that order is the source record.
6.4.5 Tie-break rule — binding. When two or more records share the same confirmation_date, the record with the highest id wins. id is the PostgreSQL creation sequence of the record and is the only tie-break key permitted. write_date, create_date, the state transition time and the amount are not tie-break keys. This rule is deterministic, it does not depend on the database collation, and it is proven by a test that creates two records with an identical date and asserts that the higher id is selected.
6.4.6 From the source record, last_confirmation_date takes the record confirmation_date and last_confirmed_balance takes the record balance field together with that record currency_id.
6.4.7 No record is selected when the candidate set is empty. In that case both displayed fields are False and no exception is raised.
6.4.8 Currency rule — binding. The two amounts of two records in different currencies are never summed, never converted and never averaged. The displayed balance is always the amount of the selected record, in the currency of that record, and the display shows that currency. A change of the company currency after the record date does not convert the displayed value.
6.4.9 Historical integrity — binding. The computation performs read operations only. It calls no create, no write, no unlink, no stored-field recompute and no business method. It never rewrites a historical confirmation record, never recomputes an old balance and never touches a snapshot. A read of the partner form must produce a byte-identical dump of the confirmation table before and after.
6.4.10 Non-stored decision and its declared consequence. The fields are not stored: no column is added, no migration runs, no recompute trigger is installed and the values cannot go stale. The consequence is accepted and recorded — the fields are not sortable, not groupable and not searchable in a list view. Adding them to any list, kanban or pivot view is forbidden. A future stored variant requires a separate architectural decision.
6.4.11 The Smart Button is untouched by the computation. Its name, position, behaviour and count remain as in V2. The computation does not read from the Smart Button and does not feed it.
6.4.12 The technical name of the balance confirmation model and of its state keys are taken from the Stage 1 inventory. A state key that does not exist in the baseline is never introduced and never assumed.

7. Permission and multi-company rules
7.1 Security files are not modified
7.1.1 The security XML file and ir.model.access.csv are byte-identical to the baseline at every gate.
7.1.2 The action and the menus reference existing groups by their existing XML IDs, resolved in the Stage 1 inventory. No group is created.
7.2 The contextual action Create Balance Confirmation
7.2.1 The action is an ir.actions.act_window bound to res.partner through binding_model_id with binding_type set to action. It is therefore available on the partner form and in the partner list without a new menu entry.
7.2.2 The action opens the existing balance confirmation creation form inside a dialog. It creates nothing on click. The record is created only when the form is saved through the existing creation path.
7.2.3 The action passes the selected partner as the default partner of the form.
7.2.4 Behaviour by selection size — binding:
Selection
Behaviour
Exactly one partner
The form opens with that partner prefilled. The partner field stays editable inside the rules of the existing form
No partner selected
The action aborts, a clear message is shown, nothing is created
More than one partner selected
The action aborts, a clear message states that exactly one partner must be selected, nothing is created, no record is created for any of the selected partners
7.2.5 Batch creation from this action is forbidden. The existing batch creation mechanism and its idempotency behaviour are unchanged and are not reused by this action.
7.2.6 The action performs no balance computation of its own and does not bypass the existing computation path.
7.2.7 Company rule — binding. The action runs in env.company. When the selected partner belongs to a company that is not env.company, the action aborts with a clear message and creates nothing.
7.2.8 Permission rule — binding. The action carries a group restriction limited to the existing group that holds the create right on the balance confirmation model. The action is not visible to a user without that right. A create attempt from a user without the right raises the standard access error and creates nothing.
7.2.9 The action is not added to any other model, is not a server action, contains no python code and calls no sudo().
7.3 The two computed fields under permissions
7.3.1 The compute runs with the rights of the current user. It calls no sudo().
7.3.2 When the user holds no read right on the balance confirmation model, the compute catches the access error and returns False for both fields. The partner form still opens. No value and no error detail is shown.
7.3.3 Record rules apply to the compute through the ordinary ORM search. A record the user cannot read does not influence the result.
7.3.4 The field group restriction is set to the existing accounting reader group of the module, resolved at Stage 1, so the block is not rendered for a user outside that group.
7.3.5 Separated permission layers — binding. The implementation and the test distinguish five layers, and each layer is tested on its own:
Layer
Object
Test proof
L1
The right to access the partner record
V3-T-MNU-06
L2
The right to read the balance confirmation model
V3-T-MNU-07
L3
The right to access the computed field on the partner
V3-T-MNU-06
L4
The application of the record rules to the compute result
V3-T-MNU-07, V3-T-MNU-08
L5
The behaviour of the fields when L2 is absent
V3-T-MNU-07
7.3.6 AccessError handling — binding. The AccessError handling in the compute catches that error class only. It does not catch a generic exception, it does not swallow a second exception, and it does not convert another error into an empty value. A test proves that (a) the missing right produces False with no error shown, and (b) any other error raised inside the search propagates to the caller and is not hidden. A test also proves that the handling never grants access that the user does not hold, and that no sudo() is used to obtain a value the user cannot read.
7.4 The five submenus
7.4.1 The five menu entries are placed under the module existing root menu. No second top-level menu is created and no existing menu is renamed.
Menu name — exact
Purpose
Domain rule
All Confirmations
Every confirmation
No state restriction. Active company and record rules apply
To Send
Confirmations ready to be sent to the partner
Restricted to the existing state keys that mean not yet sent and not closed, per the accepted menu state register row
Awaiting Response
Confirmations sent to the partner and not yet answered
Restricted to the existing state keys that mean sent and pending, per the accepted menu state register row
Confirmed
Approved confirmations
state equals confirmed exactly
Schedules
The existing confirmation schedules
The existing schedule model list. Read-only presentation. Company and record rules apply
7.4.2 Menu state register — binding gate. No new state value is introduced. The SG-0 inventory carries one row per menu, with these five columns, and no row may be left empty:
Column
Content
Technical state name
The exact state key or key list taken from the baseline model
Fixed operational meaning
The operational meaning attached to that key in this contract
Domain
The exact domain expression that the menu action carries, written in full
Active company
The statement of how env.company is applied to the domain
Permission rules
The record rules and the access rights that apply to the menu contents
7.4.2.1 The five rows are: All Confirmations, To Send, Awaiting Response, Confirmed, Schedules. A row whose purpose cannot be proven against an existing state key is recorded BLOCKED together with the proof attempt, and that menu is not implemented. The Executor does not fill a row with an invented key, a combined invented key, or a key taken from another model.
7.4.2.2 The register is accepted or rejected at SG-0. A menu implemented with a domain that differs from its accepted row is a FAIL at SG-4.
7.4.3 Every menu domain filters by the active company and is subject to the user record rules. A record outside the user rights or outside the active company is not shown in any of the five menus.
7.4.4 Each confirmation menu orders by confirmation_date DESC, id DESC. Schedules orders by its own existing default order.
7.4.5 No menu displays a count that is computed outside the standard Odoo mechanism. No hardcoded number, no cached number, no number from a different domain than the list it opens.
7.4.6 The list and search views used by the five menus are the existing views. A new list view is permitted only when the existing view cannot serve the purpose, and then it is declared in Section 3.3 before the first edit.
7.5 Multi-company — binding test matrix
Case
Requirement
User in company A, record in company B
Record is not visible in any of the five menus, does not appear in the computed fields, raises nothing
User with access to companies A and B, active company A
Only company A records are counted and displayed
Active company switched from A to B
The computed fields change to the company B values on the next read, with no restart and no cache clear
Partner shared across companies
The fields return the value of env.company only
Company with no confirmed record
Both fields are empty and no error is raised
7.6 Permission matrix — binding test matrix
Capability row
Action visibility
Computed fields
List contents
No access to the module
Not visible
Group restriction hides the block; compute returns False
Menus not visible
Read only
Not visible
Values shown, read only
Records visible inside record rules
Create
Visible
Values shown, read only
Records visible inside record rules
Full accounting
Visible
Values shown, read only
Records visible inside record rules

8. Acceptance criteria V3-AC-01 to V3-AC-36
8.1 Rule. Each criterion is one measurable statement. Each criterion has a verification method and a test reference. No criterion is accepted by narrative. The initial status of every criterion in this draft is NOT EXECUTED. A criterion with missing evidence is UNVERIFIED, never PASS.
Group 1 — Storefront and bilingual identity (V3-AC-01 to V3-AC-05)

ID
Criterion
Verified by
V3-AC-01
static/description/index.html contains the seven sections of Section 2.1.2 in the stated order, in English and in Arabic
V3-T-SF-01, V3-T-SF-02
V3-AC-02
The storefront loads no resource from a network origin; with the network disabled the page renders complete and unstyled-fallback-free
V3-T-SF-03
V3-AC-03
__manifest__.py shows only the changes of A-01, and no description file is registered under data
V3-T-SF-04
V3-AC-04
No competitor text, image, logo, layout asset, code or claim is present; the origin statement is delivered
V3-T-SF-05
V3-AC-05
Contrast is at least 4.5:1, landmarks and alt are present, focus is visible, and the four breakpoints of Section 5.6 pass in both languages
V3-T-SF-06, V3-T-SF-07, V3-T-SF-08
Group 2 — PDF Arabic and English (V3-AC-06 to V3-AC-10)

ID
Criterion
Verified by
V3-AC-06
The English PDF renders LTR and the Arabic PDF renders RTL with mirrored margins and mirrored column order. Both existing QWeb templates report_balance_confirmation and report_balance_ar are retained with their identifiers and current report actions, their appearance only is updated, and both share one data contract with no change to fields, values or template-selection logic. Direction is driven by the document language only. The A4 page frame, repeated company header, and repeated contact/page-number footer of Section 2.2.9 are present in both languages
V3-T-PDF-01, V3-T-PDF-02, V3-T-PDF-07
V3-AC-07
The customer data block and the company approval block are two distinct framed sections with no interleaved field, in both languages, including the separated blocks and signature/stamp grid of Section 2.2.9
V3-T-PDF-03
V3-AC-08
The result is stated as Matching or Not Matching in text plus a visual marker, with the two labelled text and visual checkboxes of Section 2.2.9, and the matching suite result is unchanged from the baseline
V3-T-PDF-04, and the matching tests of the prior regression reporting set
V3-AC-09
The signature box and the stamp box are present and labelled in both languages with the fixed-height grid of Section 2.2.9, and no full token appears anywhere in the PDF
V3-T-PDF-05
V3-AC-10
For the same record, the same language and the same currency settings, the amount_in_words string output of V3 equals the V2 output character for character; the text comparison result is reported separately from the visual comparison of the template, and an HTML formatting difference is never recorded as a difference of the produced text or of the accounting value
V3-T-PDF-06 (text), V3-T-PDF-07 (visual), V3-T-PDF-08 (amount and currency)
Group 3 — Portal UX (V3-AC-11 to V3-AC-14)

ID
Criterion
Verified by
V3-AC-11
The portal summary card presents reference, date, currency, balance and state with unchanged field meanings, a clear visual hierarchy, and readable badges of Section 2.2.9; no field is added to or removed from the data contract
V3-T-PTL-01
V3-AC-12
controllers/portal.py matches its Stage 1 fingerprint, and every portal route returns the same status code and the same response body as the baseline for a fixed request set
V3-T-PTL-02, V3-T-PTL-03
V3-AC-13
Token verification and portal permissions are unchanged: the 40 security tests report 0 failed, 0 errors, 0 skipped
V3-T-PTL-04 and the Security group of the prior regression reporting set
V3-AC-14
The portal card has no horizontal overflow at 360, 768, 1024 and 1440 px, every interactive target is at least 44 by 44 px, and text is readable in both languages
V3-T-PTL-05, V3-T-PTL-06
Group 4 — Partner action and computed fields (V3-AC-15 to V3-AC-19)

ID
Criterion
Verified by
V3-AC-15
The action Create Balance Confirmation is present on the partner form and in the partner list action menu for a user holding the create right, and absent for a user without it
V3-T-ACT-01, V3-T-ACT-02
V3-AC-16
With exactly one partner selected the existing creation form opens in a dialog with the partner prefilled, and no record exists before save
V3-T-ACT-03, V3-T-ACT-04
V3-AC-17
With zero or with more than one partner selected the action aborts with a clear message and creates no record
V3-T-ACT-05, V3-T-ACT-06, V3-T-ACT-07, V3-T-ACT-08
V3-AC-18
Both fields compute from exactly one record with state equal to confirmed and company_id equal to env.company, ordered confirmation_date DESC, id DESC, and are empty False when no such record exists
V3-T-FLD-01 to V3-T-FLD-06
V3-AC-19
The compute is read-only and a direct ORM write() on each of the three fields raises and changes no data, proven at server level and not by a view readonly attribute: no create, no write, no unlink, no stored recompute, no change to any confirmation record after a read, no cross-currency summation, the displayed balance carries its source currency, and the Smart Button is unchanged
V3-T-FLD-07 to V3-T-FLD-12, including the direct ORM write test of Section 6.2.1
Group 5 — Menus, permissions and multi-company (V3-AC-20 to V3-AC-23)

ID
Criterion
Verified by
V3-AC-20
The five submenus exist with the exact names and purposes of Section 7.4.1; each of the five rows of the menu state register carries its technical state name, operational meaning, full domain, active-company statement and permission rules; the implemented domain equals the accepted register row; no new state value exists
V3-T-MNU-01, V3-T-MNU-02
V3-AC-21
The content of each menu matches an independent recomputation of its domain by the auditor, with no hardcoded and no cached count
V3-T-MNU-03
V3-AC-22
The five multi-company cases of Section 7.5 behave as stated
V3-T-MNU-04, V3-T-MNU-05
V3-AC-23
The four permission rows of Section 7.6 behave as stated, and the five permission layers of Section 7.3.5 are each proven separately; the AccessError handling returns False for the missing right, hides no other error, and bypasses no right
V3-T-MNU-06, V3-T-MNU-07, V3-T-MNU-08
Group 6 — Documentation and disclosures (V3-AC-24 to V3-AC-27)

ID
Criterion
Verified by
V3-AC-24
The set of D-01 to D-10 of Section 2.4.1 exists at the exact declared paths, eight commercial files in two languages plus the glossary and the capture register, with the same section set, the same numbers and the version string 18.0.3.0.0; no document outside the set is delivered
V3-T-DOC-01, V3-T-DOC-02
V3-AC-25
Every commercial claim maps to a feature ID and an evidence artefact in Section 11; no absolute duplicate-prevention guarantee appears in either language; LIM-A keeps the approved Option B wording
V3-T-DOC-03
V3-AC-26
The disclosure set of Section 11.1 appears in both languages in D-07 and D-08, each limitation keeps its own entry, LIM-A and L-2 / IDR-11 are both retained and stated as the same residual race, and none is rewritten as resolved
V3-T-DOC-04, V3-T-DOC-05
V3-AC-27
LICENSE is byte-identical to the baseline and the licence identity in the manifest and in the listing is unchanged
V3-T-DOC-06
Group 7 — Regression and security (V3-AC-28 to V3-AC-32)

ID
Criterion
Verified by
V3-AC-28
The prior regression reporting groups run live and report 0 failed, 0 errors, 0 skipped at the baseline gate and at the final gate, with raw output delivered
the prior regression reporting set at SG-0 and SG-6
V3-AC-29
The new V3 test set runs live with at least 68 tests and reports 0 failed, 0 errors, 0 skipped
groups G1 to G9
V3-AC-30
Every file of the Frozen Register matches its baseline fingerprint, except A-02 and A-03, each of which shows only its authorized added lines plus a before/after hash pair
V3-T-SEC-01, V3-T-SEC-02
V3-AC-31
Record counts and a full table checksum of the confirmation, snapshot and schedule tables are identical before and after the whole V3 test and demonstration run
V3-T-SEC-03
V3-AC-32
No new route, no new ACL row, no sudo() in new code, and the token display rule holds in the PDF, the portal and every capture
V3-T-SEC-04, V3-T-SEC-05, V3-T-SEC-06
Group 8 — Packaging, upgrade and release (V3-AC-33 to V3-AC-36)

ID
Criterion
Verified by
V3-AC-33
A clean install on an empty database succeeds at 18.0.3.0.0 with 0 errors and 0 module-attributable warnings, and the post-install smoke checklist passes
V3-T-PKG-01
V3-AC-34
The upgrade from a V2 18.0.2.0.0 database succeeds with identical record counts, identical sampled record fields, no undeclared schema change, 0 errors in the upgrade log, and correct field behaviour after upgrade
V3-T-PKG-02, V3-T-PKG-03
V3-AC-35
The V3 archive is built from the extracted baseline as account_balance_confirmation-18.0.3.0.0.zip, with a new RELEASE_MANIFEST, a new package SHA256SUMS all MATCH, a new capture register, and a double build with identical SHA-256
V3-T-PKG-04, V3-T-PKG-05
V3-AC-36
The V2 archive recomputes to c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29 at 1,768,291 bytes at the final gate, and no document describes V3 as a commercial-ready release
V3-T-PKG-06
8.2 Total. 36 criteria across the eight mandatory groups of Section 7 of ARCH-DECISION-V3-SCOPE-001. No group is dropped and no group is reduced. A criterion is reported with one of PASS, FAIL, BLOCKED, UNVERIFIED. The acceptance tally is reported as a count per status, computed by the auditor from the raw test output.

9. Test plan — prior and new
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
9.1.1 Success condition: 0 failed, 0 errors, 0 skipped, in every one of the five sets, at every gate where the set is mandatory.
9.1.2 The V2 closure of V2-P3 and of V2-P4 was documentary and byte-level and no test was executed then. Under this contract the five prior regression reporting groups are executed live. The baseline run at SG-0 is the reference. A test that fails at SG-0 is a BLOCKED condition for the whole contract and is reported to the Architect before any edit.
9.1.3 A prior test is never modified to make it pass. A prior test that a change would break stops the stage.
9.1.4 SG-0-only environment authorization — report.url (C4). After R4 takes effect, setting report.url is permitted in new, isolated test rules only, on http://127.0.0.1:<http-port>, matching the local Odoo port and reachable by wkhtmltopdf from the test environment. This authorization applies to the SG-0 baseline test run only. No code, no test and no production environment is modified. The record of the first attempt establishes the timeout and the stop, not the root cause. The five groups are re-run in full from the start on the unmodified V2 extraction: V1 (95), Full (205), P3 (15), P4 (25), Security (40). The first-attempt log is retained, and the new settings and run logs are attached to the gate artefact. The result required is zero failures, zero errors and zero skips in every group.
9.1.5 SG-0-only isolated test-run mode (R5). Under ARCH-DECISION-V3-SG0-C5-002 and Section 0.8, the SG-0 baseline run of the five groups is executed in the two-process isolated test-run mode of Section 0.8 items C5-1 to C5-4, started only after the pre-flight asset check of item C5-5 passes. For SG-0 only, this run mode replaces the single-process --stop-after-init execution that produced the retained first-attempt log. The limits of item C5-7 apply in full, the evidence obligations of items C5-5 and C5-6 apply in full, and the success condition of Section 9.1.1 is unchanged.
9.1.6 Current matrix and historical references. The corrected matrix of R7 Section 3 is the operative baseline for current gates. Historical references to 61 Security tests or a 401-test run in prior revision records, including Sections 0.7–0.9, are retained only as history and are superseded for current gates by this Section 9.1. The groups overlap; no test is modified, removed, or counted twice, and no arithmetic sum is used as an independent-test total.
9.2 The new V3 test set — minimum 68 tests
Group
ID range
Minimum
Covers
Run at
G1 Storefront, static and bilingual
V3-T-SF-01 to 08
8
V3-AC-01 to 05
Initial SG-2 implementation; final SG-2 acceptance after SG-4; SG-6
G2 PDF Arabic and English render
V3-T-PDF-01 to 08
8
V3-AC-06 to 10
SG-3, SG-6
G3 Portal UX and route invariance
V3-T-PTL-01 to 06
6
V3-AC-11 to 14
SG-3, SG-6
G4 Partner action
V3-T-ACT-01 to 08
8
V3-AC-15 to 17
SG-4, SG-6
G5 Computed fields
V3-T-FLD-01 to 12
12
V3-AC-18 to 19
SG-4, SG-6
G6 Menus, permissions, multi-company
V3-T-MNU-01 to 08
8
V3-AC-20 to 23
SG-4, SG-6
G7 Documentation and disclosures
V3-T-DOC-01 to 06
6
V3-AC-24 to 27
SG-5, SG-6
G8 Security additions
V3-T-SEC-01 to 06
6
V3-AC-30 to 32
SG-4, SG-6
G9 Packaging and upgrade
V3-T-PKG-01 to 06
6
V3-AC-33 to 36
SG-6
9.2.1 The group G5 set contains, at minimum, these named cases: no confirmed record; one confirmed record; two confirmed records with different dates; two confirmed records with the same date and different id; a draft record newer than the confirmed record, which must not be selected; a cancelled record newer than the confirmed record, which must not be selected; a confirmed record in another company, which must not be selected; a confirmed record the user cannot read; two confirmed records in different currencies, where no summation and no conversion occur; a read-only user, where both fields render and no write is possible; a direct ORM write() on each of the three fields, which raises and leaves the data unchanged; the absence of a database column for each of the three fields; and a full-table checksum equality around a read.
9.2.1.1 Permission separation cases — binding, groups G5, G6 and G8. The set proves each of the five layers of Section 7.3.5 on its own, with a distinct test per layer, so that one passing layer does not stand as evidence for another: a user with the partner right but without the confirmation read right; a user with the confirmation read right but without the partner right; a user with both rights whose record rules exclude the confirmation; a user inside the record rules of the current company; and a user whose read right is withdrawn between two reads. The set also proves that the AccessError handling catches that class only: a deliberate unrelated exception raised inside the search must propagate, and must not be converted into False.
9.2.1.2 A test that passes only because a view attribute hides a field is not accepted as evidence for any permission layer. Every permission case is evaluated at the model layer.
9.2.4 The PDF text comparison — binding definition for V3-T-PDF-06. The test renders the same record twice: once with the baseline V2 code and once with the V3 code, using the same record identity, the same document language and the same currency and locale settings. It extracts the produced amount_in_words string from each render and compares the two strings. The result of that comparison is reported as one value of PASS or FAIL on its own. The visual comparison of the template is a separate test, V3-T-PDF-07, and its result is reported separately. A difference in HTML markup, CSS, spacing or page layout never changes the result of the text comparison, and is never reported as a difference of the produced text or of the accounting value. When the strings differ, the test reports the two strings and the first differing position.
9.2.2 Each new test carries the ID in its name so the auditor can match the raw output to the criterion without interpretation.
9.2.3 The V3 test set is delivered with the exact command used to run it and the raw output file. A summary count without the raw output is UNVERIFIED.
9.2.5 Final SG-2 acceptance after SG-4 requires the original G1 tests and acceptance criteria to be revalidated against the final storefront, including live verification within Odoo and the required live screenshots and evidence register. Deferral does not waive any G1 test or acceptance criterion.
9.3 Evidence required per test group
For every group: the raw output log, the test count, the pass and fail counts, the test run identifier, the timestamp, the module version, the database name, and the commit or archive identity of the code under test.
9.4 Independent audit recomputation
The Manager recomputes every count from the raw output. The Manager calculates the difference himself and does not copy the Executor calculation. A number that the Manager cannot recompute is recorded as UNVERIFIED.

10. Installation and upgrade plan — Stage-Gated Execution
10.1 Clean install plan
10.1.1 An empty PostgreSQL database is created for the clean install.
10.1.2 The V3 source is installed from the delivered tree, not from the V2 archive and not from the live database.
10.1.3 Install completes with 0 errors and 0 module-attributable warnings.
10.1.4 The installed module version reads 18.0.3.0.0.
10.1.5 The post-install smoke checklist passes: create a partner; create a confirmation through the new contextual action; confirm it; verify both partner fields; open the five menus; render the PDF in Arabic and in English; open the portal card; verify the Smart Button.
10.1.6 The install log, the version read-out and the smoke checklist evidence are delivered as one artefact.
10.2 Upgrade plan from V2 to V3
10.2.1 A database is created with the V2 18.0.2.0.0 archive installed, plus a representative data set: at least 20 partners, at least 20 confirmations spread across all existing states, at least 5 schedules, at least 2 companies, and at least 3 currencies.
10.2.2 Before the upgrade, the counts of every relevant table and a full checksum of the confirmation, snapshot and schedule tables are recorded.
10.2.3 The module is upgraded to the V3 source through the standard module update.
10.2.4 After the upgrade: the record counts are identical, the sampled record fields are identical, the tables checksum is identical, the upgrade log holds 0 errors, and no schema change exists other than those declared in Section 3.2.
10.2.5 No historical balance is recomputed and no confirmation record is rewritten.
10.2.6 Both computed fields behave as in Section 6 after the upgrade, including the multi-company and the no-record cases.
10.2.7 The upgrade evidence is delivered as one artefact that carries the before and the after table.
10.3 Stage-Gated Execution — binding
Execution remains subject to mandatory gate stop points. Following the closed SG-0 baseline, the authorized sequence is SG-1 → SG-3 (UX-2) → SG-4 (UX-3) → Final SG-2 Acceptance (UX-1) → SG-5 (UX-4) → SG-6 (Regression & Release). SG-2 remains INCOMPLETE — FINAL ACCEPTANCE DEFERRED and its current implementation is preserved as a temporary structural foundation. No temporary corrective storefront implementation, destructive rebuild, or final commercial acceptance is authorized by this clause. At every gate the Executor delivers the gate artefact and stops. Working ahead is forbidden except for the controlled SG-3 opening expressly authorized by this Section 10.3.
Gate authority — binding. The acceptance of a gate and the approval to move to the next internal gate are the authority of the Owner and the Executive Manager. The Architect is not the approval authority for an internal gate transition. The matter returns to the Architect in three cases only: an out-of-scope conflict under Section 1.6, a boundary change under Section 10.3.2, and the final closure decision after SG-6. This preserves the single-pass review and authorization sequence of AGENTS.md V2.1, Chapter 3.
Gate
Stage
Entry condition
Exit condition — the gate artefact
SG-0
Baseline verification
Contract approved and signed (R4: Owner signature and its SHA-256 recorded); SG-0 is BLOCKED until the evidence is complete and the gate is accepted
Extracted baseline fingerprint table; Stage 1 inventory of Section 3.5; the accepted five-row menu state register; live prior regression reporting set run at 0/0/0, all five groups re-run in full per Section 9.1.4; conflict statement of Section 1.6
SG-1
Governance lock
SG-0 accepted by the Owner / Executive Manager
Change set of Section 1.5 with every new, modified and deleted file; the frozen register reconciled to the extracted baseline; no source file edited yet
SG-2
UX-1 Storefront — DEFERRED FINAL ACCEPTANCE
SG-1 accepted by the Owner / Executive Manager; initial implementation preserved as a temporary structural foundation; final acceptance deferred until after SG-4
Final bilingual storefront; group G1 tests at 0/0/0; live Odoo storefront captures and evidence of Section 12 after UX-2 and UX-3; formal Owner / Executive Manager acceptance
SG-3
UX-2 PDF and Portal
SG-1 accepted and closed; R11 effective authorization; Owner approval of the revised gate sequence; Executive Manager authorized SG-3 directive; applicable SG-3 scope, file boundaries, acceptance criteria, and evidence requirements satisfied
Redesigned report and portal card meeting Section 2.2.9; group G2 and G3 tests at 0/0/0; the prior regression reporting set rerun at 0/0/0; the PDF and portal captures
SG-4
UX-3 Accountant Experience
SG-3 accepted by the Owner / Executive Manager
The action, the two fields, the five menus; groups G4, G5, G6 and G8 at 0/0/0; the prior regression reporting set rerun at 0/0/0; the permission and multi-company matrices
SG-5
UX-4 Documentation
SG-4 accepted and final SG-2 acceptance recorded by the Owner / Executive Manager
The five bilingual documents; group G7 tests at 0/0/0; the final capture register
SG-6
Regression and release
SG-5 accepted by the Owner / Executive Manager
The prior regression reporting set at 0/0/0; the full V3 set at 0/0/0; clean install evidence; upgrade evidence; the V3 archive, manifest and package checksums; the double build; the single evidence bundle
10.3.1 A gate artefact that is incomplete, or that carries a FAIL or a BLOCKED item, does not open the next stage.
10.3.2 A stage that requires a change outside Section 3 is an out-of-scope conflict. It stops the stage and returns to the Architect with the exact request. The Executor does not widen a boundary.
10.3.3 The version string is changed to 18.0.3.0.0 in the A-01 file only at the initial SG-2 implementation and is recorded in the change set. Deferral of final SG-2 acceptance does not authorize another version change or waive any requirement.
10.3.4 Every gate acceptance by the Owner and the Executive Manager is recorded in writing with the gate ID, the date, and the identity of the accepted artefact, and that record is appended to the change set of N-08.
10.3.5 The final closure of V3 after SG-6 is not an internal gate transition. It is the independent architectural closure decision of Section 14.3 and is outside the authority of the Owner acting alone in a chat message, of the Manager and of the Executor.

10.3.6 R11 draft gate status. SG-1: CLOSED — ACCEPTED. SG-2: INCOMPLETE — FINAL ACCEPTANCE DEFERRED. SG-3: PENDING R11 EFFECTIVE AUTHORIZATION AND INDEPENDENT EXECUTION DIRECTIVE. SG-4: NOT OPEN. Product Acceptance, Phase Closure, Commercial Release Readiness: NOT DECLARED. Opening SG-3 does not constitute acceptance of SG-2 or authorize any deferred storefront implementation. R11 is a draft pending Executive Manager issuance, Architect review of the exact final text, Owner signature, and canonical and delivered-file SHA-256 recording; no SG-3 execution directive is issued by this draft. Historical revision and SG-0-only authorization records do not open or close a current gate.
11. Constraint and commercial disclosure register
11.1 Required disclosures — verbatim, in both languages
11.1.0 Single disclosure set — binding. The disclosure set of this section is the same set that D-07 and D-08 of Section 2.4.1 must carry, and the same set that the listing D-05 and D-06 must reference. There is one definition of the set, in this table. Section 2.4 refers to it and does not define a second one. A document that carries a disclosure outside this table, or that omits one row of it, is a FAIL at V3-T-DOC-04.
ID
Disclosure
Rule
LIM-A
Residual race condition in concurrent manual V1 creation. Batch idempotency protection remains limited to its documented scope
Must stay on the approved Option B wording in Arabic and in English
L-2 / IDR-11
Residual race in concurrent manual V1 creation
Must remain disclosed
11.1.0.1 Relationship of LIM-A and L-2 / IDR-11 — binding. LIM-A and L-2 / IDR-11 describe the same remaining residual race in concurrent manual V1 creation, seen from the commercial disclosure side and from the technical limitation side. They are not two separate defects and they are not two separate fixes. Both entries are retained exactly as approved, neither replaces the other, neither is merged into a single entry, and no document presents one of them as covering or resolving the other. The wording of LIM-A stays on the approved Option B form; the wording of L-2 / IDR-11 stays as recorded. The documentation states the identity of the underlying race once, in a sentence that names both IDs, and then carries each disclosure in its own line. | L-3 | Chunk-failure path evidence uses the test-only context seam | Must remain disclosed as a limitation of the evidence, not as a resolved defect | | L-5 | The skipped_no_access reporting branch lacks an independent unit-test case | Must remain disclosed | | BAC/00120 to BAC/00122 | UNVERIFIED / NOT LIVE-VERIFIED historical records | Classification must not be changed or presented as verified |
11.1.1 No absolute guarantee of duplicate prevention is authorized in any language, in any document, in any screenshot or in any page.
11.1.2 A disclosure is never converted into a claim that the issue was handled without a technical change, a test and an independent ratification.
11.2 Claim-to-feature traceability table
Every commercial claim carries: claim ID, exact wording in English, exact wording in Arabic, feature ID, the file or view that implements it, the evidence artefact that proves it, and the version at which it was verified. A claim with an empty evidence column is removed before delivery.
11.3 Known-and-accepted statements for this contract
ID
Statement
K-01
The V2-P3 and V2-P4 closures were verified documentary and byte-level, without a live Odoo or PostgreSQL execution. V3 executes live and does not inherit that limitation as proof
K-02
The computed fields are not stored. They are not sortable, not groupable and not searchable. This is accepted
K-03
The five menu purposes are mapped to existing state keys only. A purpose without an existing key is a BLOCKED item, not a new state
K-04
The action refuses a multi-partner selection. Batch creation from this action is out of scope
K-05
V2 product acceptance remains NOT DECLARED and this contract does not advance it

12. Screenshot and evidence plan
12.1 Capture rules
12.1.1 A capture is taken from the running module at the version under test. No mockup, no design file, no edited composite, no recoloured screenshot.
12.1.2 A capture contains no real customer data, no real partner name, no real reference, no real token and no real signature image. Seed data is anonymised before the capture.
12.1.3 A capture never displays a full token. Length and a truncated fingerprint only.
12.1.4 Retouching is limited to cropping and to the removal of the browser chrome. No content is added or removed inside the captured area.
12.1.5 Each capture is registered with: file path, screen under test, language, viewport width, module version, date, and SHA-256.
12.1.6 A capture that does not match the final rendered interface at the final gate is removed or replaced before SG-6 closes.
12.1.7 Final SG-2 acceptance is deferred until after SG-3 and SG-4. The final storefront layout, commercial copy, responsive presentation, live Odoo screenshots, and final UX-1 acceptance evidence shall be completed and rechecked after UX-2 and UX-3. Current SG-2 captures are preserved as temporary evidence and do not constitute final acceptance. Final evidence shall include live verification within the Odoo application and the required live screenshot register. Customer-facing content shall not display internal Feature IDs, Disclosure IDs, Acceptance Criteria IDs, test names, or audit terminology; those identifiers remain preserved in internal documentation and acceptance evidence.
12.2 Required captures
ID
Screen
Language
Viewports
C-01
Storefront hero and features grid
EN, AR
1440, 360
C-02
Storefront workflow, gallery, requirements, FAQ, limitations
EN, AR
1440
C-03
PDF report first page with the result banner and the signature area
EN, AR
A4
C-04
PDF report page with the approval block
EN, AR
A4
C-05
Portal summary card
EN, AR
1440, 360
C-06
Partner form with the two fields and the untouched Smart Button
EN
1440
C-07
Partner list with the Create Balance Confirmation action visible
EN
1440
C-08
The five submenus, one capture each
EN
1440
C-09
The action open on the partner form with the partner prefilled
EN
1440
C-10
The multi-partner refusal message
EN
1440
12.2.1 The V2 capture set of 9 captures is preserved unchanged and is never overwritten.
12.3 Evidence bundle
One bundle at docs/output/V3-COMMERCIAL-UX-001/UNIFIED_EVIDENCE_BUNDLE_V3-COMMERCIAL-UX-001.md. It contains, in this order: the contract identity and its SHA-256; the Stage 1 inventory; the change set; the frozen register comparison; the test raw outputs with counts; the install evidence; the upgrade evidence with the before and after tables; the capture register; the claims table; the disclosure table; the open items with their status; and the NOT DECLARED statements.

12.3.1 The bundle described above is the internal audit and acceptance evidence bundle. It remains linked to Feature IDs, Disclosure IDs, Acceptance Criteria IDs, and acceptance evidence and is excluded from the commercial delivery package.
12.3.2 The commercial delivery package shall contain only customer-facing commercial artefacts and shall exclude internal audit records, contracts, gate records, governance documents, and internal test/audit evidence. No internal traceability identifier or acceptance criterion is waived or removed by this separation.
13. V3 release freeze and fingerprint verification
13.1 Build origin. The V3 tree is built from a fresh extraction of the V2 baseline archive whose SHA-256 equals c01c21ebdb2c70f2ccd9ba7c75fafec661daf41557077f9ea250fb659e6e4c29. Building from a working copy, a live database or an undocumented tree is forbidden.
13.2 Baseline integrity proof. Before the first edit and again at SG-6: the archive SHA-256, the byte size 1,768,291, the entry count 75, the RELEASE_MANIFEST count 73/73, and the package SHA256SUMS count 27/27 are recomputed and reported. Any deviation is BLOCKED.
13.3 Archive. The V3 archive is named account_balance_confirmation-18.0.3.0.0.zip. It carries the version string of the manifest, a new RELEASE_MANIFEST with its entry count and byte total, a new package SHA256SUMS verified all MATCH, and a new capture register.
13.4 Determinism. Two builds from the same tree produce two archives with identical SHA-256. A difference is a FAIL and is investigated before delivery.
13.5 Freeze status. The V3 identity is IN DEVELOPMENT until an independent architectural closure decision ratifies it. This contract does not freeze V3 and no artefact under it states that V3 is frozen, released, commercially ready or accepted.
13.6 V2 immutability. The V2 archive, its manifest, its checksums and its captures are not overwritten, not rebuilt and not deleted. The retired identity bb9dab68... is not used as a reference to any release.
13.7 Change-set completeness. Every added, modified and deleted file appears in the change set with its path, its classification, its before hash and its after hash. A file present in the archive and absent from the change set is a FAIL.

14. Delivery, audit and closure criteria
14.1 Delivery
14.1.1 The Executor delivers one internal evidence bundle per Section 12.3, one archive, one change set and one capture register. The internal evidence bundle and governance/audit records are delivered only to the internal audit channel and are excluded from the commercial delivery package. Nothing is delivered as several partial bundles within the applicable package.
14.1.2 The delivery message names the bundle path, the archive identity, the archive SHA-256, the test run identifiers and the open items.
14.1.3 A delivery that omits an artefact is BLOCKED and is returned.
14.2 Audit
14.2.1 The Manager audits the bundle and does not modify it. 14.2.2 Every number is matched against the raw result and recomputed by the Manager. 14.2.3 Every contradiction is recorded as it stands. 14.2.4 Every limitation is recorded and is not hidden. 14.2.5 An unproven statement is recorded as UNVERIFIED / NOT LIVE-VERIFIED. 14.2.6 The audit closes with three lists: what matched, what did not match, and what requires an Architect decision.
14.3 Closure conditions for V3 — all ten are required
ID
Condition
CL-01
The four packages UX-1 to UX-4 are complete
CL-02
The prior regression reporting groups pass live at 0 failed, 0 errors, 0 skipped
CL-03
The new V3 test set passes live at 0 failed, 0 errors, 0 skipped
CL-04
The clean install and the upgrade from V2 both succeed, with evidence
CL-05
Every capture matches the final rendered interface
CL-06
Arabic and English are consistent in section set, numbers, claims and disclosures
CL-07
The commercial disclosures are correct and complete in both languages
CL-08
The archive matches the change set and the fingerprint register
CL-09
The independent audit report is accepted
CL-10
The Owner ratifies the closure in a written decision
14.3.1 This contract declares none of the ten conditions. It defines them. Closure is an independent architectural decision and is outside the authority of the Manager and of the Executor.
14.3.2 Final SG-2 acceptance shall be reviewed and formally recorded by the Owner and Executive Manager after SG-4 and before SG-5. It shall include final Arabic and English commercial presentation, responsive layout and readability, removal of internal technical and audit terminology from customer-facing content, live verification within Odoo, required live screenshots and evidence register, preservation of internal traceability identifiers, and confirmation that the commercial delivery package excludes internal audit records and governance documents. SG-2 remains unaccepted until that formal record exists. Final V3 closure remains an independent architectural decision after SG-6 under Section 14.3.1.
14.4 What remains NOT DECLARED after this contract

V2 product acceptance NOT DECLARED. V3 product acceptance NOT DECLARED. V3 phase closure NOT DECLARED. V3 commercial release readiness NOT DECLARED. V3 final architectural closure NOT DECLARED. Execution authorization: ISSUED — conditional, EFFECTIVE FOR SG-0 ONLY — 2026-12-19; no gate beyond SG-0 is open. R4 was Owner-signed on 2026-12-16 and is superseded by R5. R5 was Owner-signed on 2026-12-17 and is superseded by R6 for the SG-0 extraction and reference-transition mechanism only. R6 is Owner-signed and in effect for SG-0 (2026-12-19; SHA-256 recorded in the delivery record of 2026-12-19); the execution authorization is EFFECTIVE FOR SG-0 — R6 SIGNED — 2026-12-19, under Sections 9.1.4, 9.1.5 and 0.9; SG-0 remains BLOCKED and SG-1 is not open until the gate evidence is complete and the gate is accepted per this contract. The historical records BAC/00120 to BAC/00122 remain UNVERIFIED / NOT LIVE-VERIFIED.

14.4.1 R11 draft gate status is stated in Section 10.3.6. R11 remains pending Executive Manager issuance, Architect review of the exact final text, Owner signature, and canonical and delivered-file SHA-256 recording. R10 remains the sole authorized contract revision and its status is preserved in Section 0. SG-3 remains PENDING INDEPENDENT EXECUTION DIRECTIVE. No SG-3 execution is authorized by this draft.

Annex A — Decisions taken under the Section 8 delegation, submitted for ratification
Each row is a decision the Manager took because Section 4, 7 and 8 of ARCH-DECISION-V3-SCOPE-001 delegated it. Each row was ratified, or ratified with constraints, by ARCH-DECISION-V3-CONTRACT-APPROVAL-001 Section 2. None of these rows is an expansion of Frozen Core.
ID
Decision
Ratification — 2026-12-16
Binding constraint attached
CR-01
last_confirmed_balance_currency_id is added as a non-displayed technical companion of the Monetary field
CONDITIONALLY APPROVED
The field is not stored and adds no column
CR-02
models/__init__.py and tests/__init__.py receive an append-only import exception; __manifest__.py receives the version bump and the append-only registration
CONDITIONALLY APPROVED
Addition only. No existing line is modified, removed or reordered
CR-03
The contextual action refuses a selection of zero or of more than one partner
APPROVED
No batch creation path is introduced
CR-04
The two fields are non-stored computed fields, placed on the partner form only, and excluded from every list, kanban and pivot view
APPROVED
The fields are not shown in lists or analytic reports, and a non-stored field is never converted to stored under this contract
CR-05
The five menu purposes are mapped to existing state keys through the SG-0 menu state register, with no new state value
CONDITIONALLY APPROVED
Existing state keys only. A purpose without an existing matching key is BLOCKED for that part and no substitute state is invented
A.1 Binding constraints carried from the ratification — all in force. No new ACL row and no new permission group. No sudo(). No new table, stored column, cron, controller or route. No change to the balance computation engine or to the signature and objection logic. No conversion of a non-stored field to a stored field inside this contract. No change to the current Smart Button.
A.2 Annex A closing statement. Every row of this annex is ratified, or ratified with the constraint stated beside it. The authorization to begin SG-0 rests on Section 0 and on the approved authorization text of Section 0.2. No gate beyond SG-0 is open.
