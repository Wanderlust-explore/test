# 02 · Requirement-by-requirement gap analysis

Legend: **R** reuse substantially; **M** reuse presentation/concept and modify boundaries; **N** new core capability. This reflects committed source on baseline; it is not a live pass report. Phase references follow [05_ROADMAP](05_ROADMAP.md).

| Requirement | Current evidence | Decision | Proposed capability / acceptance | Phase |
|---|---|---|---|---|
| Multiple coaching institutes | Personal owner fields only in schema | N | Institutes, membership, tenant scope on all academic and business rows; cross-tenant read/write denied at API, file, and export layers | 1 |
| Owner | Personal content ownership | N | Institute owner manages structural settings, invites admins, designated billing authority, audited transfer | 1 |
| Super admin | No platform role model | N | Platform-level provisioning, suspension, support; no default student-content access, MFA/audit | 1 |
| Institute admin | Studio named admin, no authorization | N | Manage one institute's staff/students/batches/policies; scoped publishing; no platform permission | 1 |
| Teacher | No role model | N | Assigned course/batch authoring and cohort results, no unauthorized student/finance access | 1 |
| Student | Guest or auth identity | M | Login -> approved membership -> enrolled batch/catalog; private own dashboard, never teacher keys | 1 |
| Signup/login | useAuth and AuthGate | M | Verified email, membership invitation/approval, session refresh and account switching; student signup cannot set role | 1 |
| Password reset / approval | Reset email helper, no complete UI; no approval state | M/N | Recovery callback + set new password, rate limits/generic errors; pending/active/rejected/suspended membership gates | 1 |
| Batches/enrollment | None | N | Course/batch dates/time zone, teacher assignment, bulk enrollment/download template, revoke/reactivate, entitlement link | 1 |
| Exam library | Dashboard personal/global public papers | M | Tenant exam catalog, series, publication/window, access eligibility | 2 |
| Test timer | Browser deadline/time, auto-submit while page open | M | Server start/deadline, clock offset UI, server expiry job, explicit offline/late policy | 2 |
| Sections | PaperJSON optional sections | M | Section version rules, ordered questions, section time/cutoff/navigation, optional independent timers, constraints enforced server-side | 2–3 |
| Negative marking | Client grader per item/default, score floor | M | Trusted versioned scorer, decimal precision, blank 0, optional floor policy, test all wrong/fractional marks | 2 |
| Palette | ExamInterface + QuestionPalette | R/M | Not visited/visited unanswered/answered/marked/answered+review, section nav, accessible colors/text, server-ack status | 2 |
| Auto-save | Whole session local every five seconds | M | Changed-answer patch in bounded batches with idempotency, revision and last acknowledged state; no full paper keys | 2 |
| Resume | Single local session by paper ID | M | Same attempt on authorized device, canonical server deadline and saved answers, explicit cross-device conflict/lease | 2 |
| Auto-submit | Browser interval | M | Server due-attempt finalizer and retryable transactional scoring; expired submit cannot extend time | 2 |
| Results | Personal score and responses | M | Immutable result revisions, policy-determined solution release, disputes/correction, exports | 2 |
| Rank | Not evidenced | N | Version/cohort-specific final scores, documented tie semantics and percentile; pseudonym opt-in leaderboard | 2 |
| Analytics | Personal subject/topic/time charts | M | Tenant/cohort reports, trend, question difficulty/discrimination with adequate sample, enrollment funnel, no fake zero | 2–4 |
| Question bank | Entire papers contain questions | N/M | Canonical versioned items/private keys/tags/source/licence, search, author review, swap and reuse without affecting old tests | 2 |
| Bulk import | Validated JSON paper/batch | M | JSON + CSV template now, XLSX later; dry-run, mapping, duplicate strategy, bounded worker, row errors, idempotency | 2 |
| Notes assign student/batch/course/series | Personal note CRUD and book hierarchy | M/N | Institute-authored note revisions and explicit typed assignments, effective entitlement, scheduled release/revoke, version snapshots | 2–3 |
| Course builder | Books/chapter notes, ordering | M/N | Versioned course→section→lesson, content type, reorder, prerequisites, draft/publish, teacher/admin approvals | 3 |
| YouTube | Interactive HTML support ≠ controlled video | N | Public free/teaser links only, compliant embedded player; provider token for premium content | 3 |
| PDF | Browser text extraction from PDFs/DOCX | M | Original licensed PDF private bucket + metadata/extracted optional text + signed URL and safe viewer | 3 |
| Lesson quizzes | General MCQ papers | M | Low-stakes quiz linked to lesson; separate exam/practice modes, server checks if completion gates lessons | 3 |
| Progress | Planner/personal review progress | M | Per-enrollment lesson events, authoritative completion rules, retry-safe; no forged credentials | 3 |
| Certificate | None | N | Completion criteria, issuer/date/version, unique validation code, revocation; no unsubstantiated accreditation | 3 |
| Public/private content | Public/private paper read, notes owner-only | M | Draft, public catalog/preview, institute members, specific entitlements; public metadata only and no ranking keys | 1–3 |
| Bundles | None | N | Products mapped to multiple content entitlements; scoped, validity, active/refunded states | 4 |
| Subscriptions | None | N | Plan/prices/period, renew/cancel/expire, gateway webhooks, reconciliation, grace policy | 4 |
| Payments | None; static client | N | Manual pilot ledger then payment provider orders/webhooks, amount validation, idempotency, refund/revoke | 4 |
| Ebooks | Books and HTML/text reader | M | Licensed EPUB/PDF catalog, private deliverable, reading position, permitted download and watermark, no arbitrary download promise | 3 |
| Live classes | None | N | Schedule and gated join link, external provider; recordings via video host, attendance/check-in; webinar vs interactive video separately | 4 |
| Notifications | Planner due reminder and PWA UI | M/N | In-app scoped notifications + opt-in email/push, templates, audit/idempotent outbox; no broad broadcast by teachers | 3–4 |
| Admin reports | Personal analytics only | N/M | Enrollment, attendance, course/test outcomes, export with access control and audit; platform service usage aggregates | 2–4 |
| Security/privacy | User-based SQL and local cache | M/N | Separate new DB, least privilege auth/RLS/storage, no answer keys, server writes, safe logs, account cache tests, no unattended migrations | 0–1 |
| Commercial deployment | GitHub Pages static workflow | M | Commercial permissible static host and Edge backend, env separation, preview staging, CI tests/release approvals | 0–1 |

## MVP contract

MVP is **tenant foundation + secure test series + basic institute notes**, not a full marketplace. Institute owner/admin creates batch, invites teacher/student, teacher imports reviewed question bank and drafts test, admin approves publication, enrolled student starts/resumes/submits a timed MCQ, results become available when policy permits and cohort ranks reconcile. Admin sees report; other institute and unauthenticated callers see no private data. All 5 roles exist with minimum useful permissions; minimal free public preview. A manual enrollment ledger may be used only if approved, no implied real payment verification. Course builder, video delivery, certificates, recurring billing and interactive live classes staged afterward.

## What not to port unchanged

- Raw_json containing answer keys -> explicit item/version + private key records.
- Local graded attempts/sync, global cache and service worker authenticated GET cache -> server-owned exam and scoped practice store.
- Global public paper policies, client role assumptions, review RPC privileges -> scoped membership/RLS/transaction design.
- Personal note/attempt data into institute tenant -> opt-in mapping only. Previously shared/public questions never promise secrecy.
- GitHub Pages as commercial hosting -> preserve personal site; stage commercial app separately.
