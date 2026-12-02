# 21 — AP-F03 Login States & Dashboard Role Variants
2026-12-02 · DRAFT / awaiting user approval. Existing A-01/A-02 baseline approvals remain valid; variants are new. D-070/D-071 and AP-D02/AP-D05 apply.
## Artifacts
AP-F03-login-dashboard.html (standalone), AP-F03-source.zip (index.html, app.js, shared/styles.css, shared/components.js). Shared CSS and UI helpers copied from approved AP-F02 archive. No live authentication or production authorization.
## A-01 states
LS-01 normal; LS-02 invalid credentials; LS-03 MFA challenge; LS-04 invalid/expired MFA and retry; LS-05 expired session and re-login; LS-06 locked/disabled with generic feedback; LS-07 rate limit; LS-08 recovery request with generic response; LS-09 network error. Super Admin always goes through simulated MFA; other roles may encounter MFA based on demo scenario; sensitive action step-up is still required per policy. Demo code 123456 only, never use real credentials. Actual rate limit, verification method, recovery and session policies OPEN.
## A-02 variants
One permission-adaptive dashboard, not five independent products. ACCOUNT_ADMIN: scoped parent accounts, activation/delivery; SUPER_ADMIN: parent and admin management, conditional content only if explicitly granted; CONTENT_REVIEWER: scoped content queue (A-12 FUTURE); SUPPORT_OPERATOR: scoped support only after explicit illustrative grant; multi-role fixture ACCOUNT_ADMIN + CONTENT_REVIEWER. No raw child records. Audit conditional for every role. Role switch is test-only and returns to login. Scope and conditional permission controls are synthetic, not a final authorization matrix.
Dashboard states: normal, loading, empty, error, partial failure, permission revoked. Unauthorized counts and panels hidden. Details opened on demand. Sidebar entries point to explanatory dialogs in this demo; actual cross-screen routes and shared state deferred AP-F04.
## Proposed review decisions
| ID | Proposal | Status |
|---|---|---|
| APF03-D01 | Approve nine login/recovery states, generic authentication errors and separate session expiry feedback. | PROPOSED |
| APF03-D02 | One adaptive dashboard for four roles and multi-role; widget/navigation availability derived from effective authorization, not role name alone. | PROPOSED |
| APF03-D03 | Explicit conditional permission and scope gating for dashboard metrics, content and audit; deny by default; no child learning data exposed. | PROPOSED |
| APF03-D04 | Distinguish loading/empty/error/partial/denied; keep critical warnings visible and secondary detail on demand using approved components. | PROPOSED |
## Limits
Node syntax checks passed app.js and shared/components.js. Browser interaction regression, measured CLS, accessibility QA and Figma updates not performed. Exact fixture labels/counts, login layout and partial-failure selection illustrative. No credentials transmitted, real MFA, email, throttling, persistence or backend. A-12 not automatically MVP. AP-F04 follows approval.
