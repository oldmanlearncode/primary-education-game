# 22 — AP-F04 Unified Admin Portal Prototype
2026-12-02 · AP-F04.1 foundation APPROVED (D-073); AP-F04.2–6 pending.

User instructed: “Tốt hãy giữ các nguyên tắc đã thống nhất trước và triển khai.” Preserve D-051, D-062, D-070, D-071, D-072; no change to existing screen approvals or MVP scope. Integration approach INT-01…08 accepted for prototype work; implementation choices not product architecture decisions.

## AP-F04.1 delivered
- Reused actual AP-F03 source and shared AP-F02 styles/UI helpers.
- Modular scripts: shared/mock-data.js, store.js, permissions.js, router.js; services/auth-service.js; screens/auth-dashboard.js.
- A-01 login and A-02 adaptive dashboard; hash routes with authorization checks for parent/admin/content/support/audit entry points; actual A-03…12 workflows not yet integrated.
- Dashboard counts derived from scope-filtered fixtures. Conditional grants default off, separate illustrative audit/content/support options. Audit display restricted to current demo role's login events within assigned scope, pending real policy.
- Store persists only synthetic fixtures and demo login audit with LocalStorage fallback in memory; explicit reset. Session and grants not persisted. No real authentication, MFA, authorization, immutable audit or server.
- Conversation artifacts AP-F04.1-foundation.html and AP-F04.1-source.zip; source not committed to GitHub in this step.

## Verification
Node syntax checks passed; logic test has 17 assertions covering demo credential/MFA checks, grants, scope, revocation, multi-role and persistence write/reset. Browser smoke test attempted file and localhost; both blocked by administrator policy in Chromium. Browser interaction, accessibility and measured CLS NOT verified; test script included for local rerun. A-12 remains FUTURE/scope review.

## Plan
AP-F04.2 Parent Account Operations A-03–07, shared mutations and audit; .3 Admin and permissions A-08/09; .4 Audit and support A-10/11; .5 Content quality A-12 V5; .6 integration review. AP-F05 full QA; AP-F06 documentation; AP-F07 Figma; AP-F08 final acceptance.


## 2026-12-02 — D-073 / AP-F04.1 approval

**CONFIRMED by user:** “OK đồng ý với triển khai AP-F04.1 và các đề xuất khác.” AP-F04.1 Application Foundation is **APPROVED at prototype level**; INT-01…INT-08 confirmed for unified prototype integration (single source of truth, reusable components, permission-aware navigation, consistent audit, synthetic state persistence, resettable environment, layout stability, progressive disclosure). Existing D-051/D-062/D-070/D-071/D-072 and MVP scope remain unchanged. Node syntax and 17 logic assertions passed in the preceding delivery; browser smoke test was blocked by environment policy, and browser interaction, accessibility, measured CLS, production security and real backend remain unverified/not implemented. Source ZIP remains a conversation artifact, not committed here. Next: AP-F04.2 Parent Account Operations (A-03…A-07), shared account/invitation mutations, scope-aware views and audit. AP-F04.3–6 and AP-F05–08 remain pending.


## AP-F04.2 — 2026-12-02 — APPROVED (D-074, 2026-12-03)
Extended actual AP-F04.1 archive with parent-service.js and parent-operations.js (combined A-03…07 module), shared Store transaction helper, existing Router and UI components. A-03 search/filter/sort/pagination; A-04 email/name/send toggle, duplicate check and partial delivery failure; A-05 details/actions/history; A-06 confirmation modal with reason/acknowledgement and conflict/revocation/network scenarios; A-07 independent account/token/delivery filters, pagination, resend/revoke and send-later. Dashboard counts read shared data; mutation and audit saved together in synthetic Store. Conditional support invitation rights not implemented (deny by default); audit restricted to own role fixture and grant. Restore prior account status and block active/offline suspension in demo are illustrative choices, not final policy. A-03…07 layout adapted, not pixel-identical. AP-F04.3–6 pending. Source in conversation AP-F04.2-source.zip and AP-F04.2-parent-operations.html, not committed as product code.
Verification: Node syntax checks and 17 foundation + 25 parent assertions passed (service/store scope, duplicate, partial delivery, replacement/revoke, transition, stale revision, errors, persistence/reset). No browser E2E, visual regression, measured CLS or accessibility pass claimed. PAC-01/02/13/14 UI criteria still require browser review; no real email/token/auth/audit backend. Existing approvals remain unchanged.


## 2026-12-03 — D-074 / AP-F04.2 approval

**CONFIRMED by user:** “Đồng ý với các thiết kế và đề xuất hiện tại”. AP-F04.2 Parent Account Operations (A-03…A-07) **APPROVED at integrated prototype level**.

| ID | Decision | Status |
|---|---|---|
| PAC-D01 | Restore to the prior account status rather than automatically activating an unactivated account. | CONFIRMED |
| PAC-D02 | Conservatively block suspension during an active or offline unsynced learning session in the prototype; production policy remains OPEN under AD-05. | CONFIRMED (prototype behavior only) |
| PAC-D03 | Maintain consistency between business mutations and audit events in a shared simulated transaction; actual backend transaction architecture remains OPEN. | CONFIRMED (integration principle) |

Previous delivery reported 42 Node assertions passing; browser E2E, visual regression, accessibility and measured CLS remain pending. PAC-01/02/13/14 still need UI verification. Conditional Support Operator invitation rights not implemented, deny by default. No production backend, real email/token handling or immutable audit. Source remains conversation artifacts, not committed to repository in this step. Existing INT-01…08, UX-GLOBAL-01/02 and MVP scope unchanged. Next AP-F04.3 Admin & Permissions (A-08/A-09), including multi-role, role diff confirmation, MFA simulation, last Super Admin protection, self-edit guard and scoped audit. AP-F04.4–6 and AP-F05–08 pending.


## AP-F04.3 — 2026-12-03 — APPROVED (D-075, 2026-12-04)
Integrated A-08 Admin User & Role Management and A-09 confirmation in the actual AP-F04.2 source. New admin-service.js and admin-operations.js: scope-aware searchable/filterable/paginated directory, pending account creation with multiple roles, role diff, disable, reason/acknowledgement/step-up MFA, stale revision/revoked/unknown network/MFA expiry feedback, no self-edit/disable, active last-Super-Admin invariant, shared Store mutation and audit with before/after role/status and no MFA code. Dashboard derives effective roles from stable fixture identity on login/render; backup Super Admin ADM-07 enables review. New accounts remain pending; no activation flow. Audit preview/history remains limited to existing synthetic role/scope grant. Source and standalone HTML conversation artifacts AP-F04.3-source.zip and AP-F04.3-admin-permissions.html; source not committed here. A-10 interim, A-11/A-12 placeholders.
Implementation choices for review: AMP-D01 stable demo identity and current roles from Store rather than role-name impersonation; AMP-D02 require at least one assigned role (empty-role product policy remains OPEN), step-up demo MFA for create/change/disable; AMP-D03 isolated v2 LocalStorage key for new identity fixtures, no migration from v1; no cross-tab sync or production session invalidation. All CONFIRMED for prototype (D-075), prior D-074/INT/UX and MVP boundaries unchanged. 17 foundation +25 parent +39 admin assertions passed (81 total); JS syntax and ZIP integrity passed. Browser smoke attempted localhost and failed ERR_BLOCKED_BY_ADMINISTRATOR before interactions; included smoke-admin.py for local rerun. No E2E, accessibility or CLS pass claimed. Next AP-F04.4 after review.


## 2026-12-04 — D-075 / AP-F04.3 approval

**CONFIRMED by user:** “Ổn ồi ông. Tôi đồng ý các màn hình và các đề xuất của ông.” AP-F04.3 Admin & Permissions (A-08/A-09) **APPROVED at integrated prototype level**.

| ID | Decision | Status |
|---|---|---|
| AMP-D01 | Stable demo account identity; resolve current assigned roles from Shared Store and re-evaluate effective authorization. | CONFIRMED |
| AMP-D02 | Require at least one assigned role in the prototype; require simulated step-up MFA for create Admin, role changes and disable. Empty-role production policy and real MFA implementation remain OPEN. | CONFIRMED (prototype behavior and UX) |
| AMP-D03 | Version synthetic LocalStorage schema/key when fixtures change; v2 remains isolated from v1, no automatic migration or deletion of old data. | CONFIRMED (prototype strategy) |

Existing D-051, AD-01…AD-12, INT-01…08, UX-GLOBAL-01/02 and MVP boundaries remain unchanged. Previous delivery reported 81 Node assertions passing (17 foundation + 25 parent + 39 admin), syntax and ZIP checks passing; browser smoke blocked before UI interaction. Browser E2E, accessibility, measured CLS, cross-tab synchronization, actual session invalidation, Admin activation and backend authorization remain pending/not implemented. Source remains conversation ZIP/HTML, not committed here. **9/12 screens integrated and approved at prototype level**, not production acceptance. Next: AP-F04.4 Audit & Support (A-10/A-11), including scoped read-only audit search/filter/pagination/detail, support ticket recovery, conditional permissions, no credential exposure or suspension bypass, shared Store/audit consistency. AP-F04.5–6 and AP-F05–08 pending.


## AP-F04.4–AP-F04.6 — 2026-12-04 — DRAFT / joint review
User requested implementing all three stages before one review. Extended actual AP-F04.3 ZIP source. A-10 centralized read-only audit with current actor ID, domain/scope/context and explicit audit grant, structured metadata allowlist, search/filter/date/outcome/subject/severity/pagination and nested event details. A-11 assigned ticket list and reset request/resend/escalation, shared parent invitation helper and transactional audit, no suspension bypass or credential exposure. A-12 V5 adapted to common shell: independent review/serving, versioned answer/explanation correction (QR-101 6→8), aggregate impact preview, simulated approval (old version still quarantined, no publish/recalculation), bulk escalation, on-demand report history with Chi tiết popup and six-event preview/full content Audit. Report history uses canonical events with contextual report authorization; global Audit needs separate grant. All 12 screens integrated as low-fi prototype, new stages awaiting approval. A-12 remains FUTURE/scope review.

### Proposed integration decisions (not confirmed)
- AUS-D01: conservative own-actor audit with current domain permission/scope/ticket context; contextual report history distinct from global audit. Cross-actor audit rules OPEN.
- AUS-D02: explicit support grant plus assigned ticket and target state; reset request/resend/escalate only; failed delivery remains IN_PROGRESS; no unlock/MFA bypass. Production conditional grants and ownership policy OPEN.
- CQU-D01: old defective version must be quarantined before simulated approval; no automatic publication; impact preview only, preserve original version; bulk flag blocks correction and permits escalation. Actual learning amendments and serving/notification policies OPEN.
- INT-R01: isolated v3 LocalStorage fixtures, no v2 migration; reset UI state on identity/session switch, canonical audit data.

### Integration verification
All JS syntax and ZIP checks passed. Node tests: 17 foundation +25 parent +39 admin +70 operations =151 assertions PASS. Chromium via Playwright page.set_content (standalone markup, avoids localhost restriction): four interaction groups passed (parent create/partial send/resend and audit search/detail; admin create/role diff/MFA; support resend and scope denial; content quarantine/triage/correction/impact/resolve, nested history popup, bulk escalation, audit filtering/paging and grant denial). No uncaught page errors in run. 390px screenshot taken, not full responsive/accessibility review. Browser server/file load and persistent reload, full E2E, measured CLS, accessibility remain unverified; A-06 transition tested in Node, not explicitly rerun in browser. Audit structured fields sanitized but free-text reasons not automatically redacted; no comprehensive failed-attempt audit, real auth/email, reset, content publishing, scores, immutable audit or server. Conditional Support content triage denied, not implemented. A-12 answer/explanation only, not arbitrary image/text edits or invalid-report dismissal. Figma unchanged. Layout adapted not pixel-identical. Source ZIP and review Markdown delivered in conversation, not committed as product code. Existing D-051, D-062, D-070–075 and INT-01–08 remain unchanged.

Next: joint approval AP-F04.4–6 and four proposed decisions, then AP-F05 full QA, AP-F06 documentation, AP-F07 Figma, AP-F08 final acceptance.


## AP-F04.4–AP-F04.6 — 2026-12-04 — integrated review DRAFT
User requested combined delivery through AP-F04.6 for one review. Extended actual approved AP-F04.3 source. A-10 unified read-only audit filters/search/pagination/detail, canonical metadata and basic allowlist; A-11 assigned ticket workflow, guidance, invitation reissue, delivery failure/retry, resolution/escalation; A-12 separate review and serving statuses, versioned answer/explanation proposal, simulated impact preview, resolution, on-demand history and full filtered audit. Shared Store and dashboard counts updated. A-06/A-09 remain modal states. Source and standalone HTML delivered as conversation artifacts AP-F04.6-source.zip and AP-F04.6-unified-admin-portal.html; not committed as product code. A-12 FUTURE scope unchanged.

### Proposed integration decisions (awaiting explicit user approval)
- AUS-D01: A-10 and audit previews default to own actor events in assigned scope with explicit audit grant, not cross-admin read access; report transition history uses content-scoped authorization independently. Broader audit policy OPEN.
- AUS-D02: A-11 uses explicit illustrative support grant plus ticket assignee and resource scope, allows controlled replacement invitation for pending parent only; locked/Admin-MFA tickets escalate, no direct unlock; failed delivery cannot be resolved. Exact conditional permission policy OPEN.
- CQ-D01: independent review/serving state, emergency quarantine before triage, immutable original question and separate correction proposal/impact preview. Closing review archives corrected proposal but does not publish it or recalculate results; original remains quarantined if isolated. Real publication, amendments, parent notification, bulk incident policy OPEN.
- INT-D09: isolated v3 mock storage key (v1/v2 untouched); no migration or multi-tab synchronization. Fixtures adapted from V5; no seeded historical transitions carried over. Generate events for history tests.

### AP-F04.6 integration review
All 12 IDs represented in one prototype, A-01–09 inherited/adapted, A-10–12 newly integrated. Node syntax checks passed, 17+25+39+53=134 reported assertions passed; ZIP integrity passed. Chromium file navigation returned ERR_BLOCKED_BY_ADMINISTRATOR before UI interaction. No end-to-end browser/visual/CLS/accessibility certification. Smoke scripts included for local rerun, new script not executed successfully. Audit free-text fields synthetic; no production redaction, backend, email, token secret, real auth/session enforcement or immutable audit. A-10 visibility deliberately narrow; support invitation mutation shares Store but not all ParentService issue internals. A-12 full audit only own actor with audit grant; report history can show scoped canonical events. No historical learning recomputation or version publication. No approval implied; AP-F04.4–6 awaiting consolidated review; AP-F05–08 pending.
