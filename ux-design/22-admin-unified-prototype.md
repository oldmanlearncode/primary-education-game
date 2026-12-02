# 22 — AP-F04 Unified Admin Portal Prototype
2026-12-02 · AP-F04.1 foundation delivered for integrated review; AP-F04.2–6 pending.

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
