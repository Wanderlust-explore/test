# 06 · Product improvements and decision list

This is a proposed backlog, not implementation authorization. Ranking is intentionally conservative. A coaching institute buys predictable workflow/security and results, not feature count.

## Must — before pilot / commercial MVP

| Improvement | Why | Acceptance |
|---|---|---|
| Separate private commercial product and dev/staging database | Preserve existing personal workspace; avoid cross-user legacy data or answer leakage | Original source/site unchanged; no real data in staging |
| Institute switcher and explicit context | A person may be in multiple roles/tenants | Tenant and active role visible; sensitive server check on every request; signout/cache clear |
| Default-deny RLS, role/membership lifecycle and audit | Student data and grades are sensitive | Two-tenant policy matrix tests pass, no cross-scope role changes or reads |
| Secure exam scorer and question-bank versioning | The existing browser grader is not trustworthy for ranked exams | No keys before authorized release, server-defined expiry, stable answer/result revisions |
| Autorecovery UX | Weak mobile internet is normal | Visible saved/pending timestamp, reconnect resumes last ack, clear expiry rules, no false success |
| Import quality workflow | Institutes need repeated efficient paper creation | CSV/JSON template, row validation/dedup and review, source/license/solution fields, dry run then commit |
| Instructor/student polished mobile flows | Fast onboarding and smoother instruction | Invites, batch enrollment, import, publish, start/submit and results easy on 360px width, keyboard/a11y, consistent design tokens and no clipping |
| Reports and retention | Institutes need reliable evidence of outcomes | Accurate server results and cohort export; avoid seven-day purge of official records; explicit privacy/retention |
| Payment and video truthfulness | Protect budgets and trust | Manual ledger clearly manual or verified payment; no claim YouTube private/unlisted is protected; no unexpected hosting fees |
| Security handling of original tracked env and historical warning | Public code history could contain credentials | Owner privately validates types/rotation, no secrets in code or logs; test new environment safe. This analysis did not inspect values or assert live exposure. |

## Should — after MVP stabilization, before paid growth

- Test report comparison: per-subject accuracy, time per question and topic trend, candidate vs cohort percentile, weak area recommendations; server source with sample sizes and opt-in pseudonymous ranking.
- Teacher productivity: source-linked question cloning with version lineage and shared tenant-approved bank, duplicate detection, batch archive, bulk assignment templates, result-release calendar and roster filters.
- Responsive course builder with drag ordering, preview as student, accessibility labels, draft/approval, re-use approved media and note revision. Show mandatory vs optional learning, not arbitrary completion percentages.
- Study plan integrated with class/exam calendar, spaced repetition after release, private flashcards and handwritten whiteboard; preserve personal tools separately and allow explicit import.
- Local languages (Hindi, Gujarati plus English initially if audience needs), content translations and bilingual questions; math formatting and diagrams accessible, read-aloud captions; low bandwidth images, PWA app shell, optional public offline material only.
- Good explanations with solutions and why distractors wrong, teacher-curated weak-topic paths; no AI-generated authoritative answer without review.
- Instructor analytics: attendance (from consented provider), course progress, at-risk groups aggregated, notifications preferences; no invasive monitoring.
- Billing/cost metering by institute, soft quota alerts, course watch-hours and storage costs, peak-capacity scheduling; avoid denying active exam due to budget cap. Transparent plan limits and refund policy.
- Support workflow: user feedback/report an issue, ticket linked to test version and request ID without revealing answers or personal data, correction review and notification.
- Backup/export and lawful access: school/admin export scoped, student's privacy requests, audit export access, anonymized reporting, restore drills.

## Later — only when demand validates it

- Full marketplace: instructor discovery, ratings with moderation, creator onboarding, revenue sharing, verification, complaints/refunds and regulatory/legal review, not free-form payment custody.
- Adaptive learning recommendation/AI explanations: teacher-reviewed item sources, minimal student data, explicit provider cost cap, no reckless personal profiling; offline or rules-based recommendations first.
- Numeric/multi-select/manual rubric, essay marking workflow, sectional/tier cutoffs, randomized pools at equivalent difficulty, adaptive assessments; re-grading workflow with approved key revisions. Specialized exam fidelity only from official rubric.
- Protected video advanced DRM, mobile offline licensing, enterprise SSO, custom institute domain and branding, native apps, multi-region, institutional SIS integration, API/webhooks. Only after cost and security proof, not default.
- Discussions, peer assignments, projects, mentor office hours, parent/guardian portal if consented, verified certificates and optional accreditation integrations. Do not expose rankings/minor identity by default.
- Live class recording/interactive native classroom; begin with external meeting provider and attendance.
- Advanced gamification, referral/discounts, catalog SEO, recommendations, study reminders; avoid manipulative/streak pressure.
- Reporting warehouse/read replicas/queues beyond Postgres only after measured evidence.

## Approval questions — stop here

**Answer these before any implementation.** Defaults are proposals, not decisions.

1. Commercial target: small/medium coaching centers as B2B first (recommended), or direct marketplace? Initial brand/domain and whether to reuse visual identity?
2. Confirm institute Owner vs Platform Super Admin distinction. Can one account belong to more than one institute? Can teachers cross-teach? Is an institute admin allowed to publish tests and manage refunds, or require a separate permission?
3. Initial institute count, target users, peak concurrent tests and first exam syllabus (SSC, banking, school, etc.)? Are any students minors? Laws/guardian consent, privacy and support expectations?
4. Approval flow: invite-only pilot recommended; allow public join request? Email verification or phone OTP? Who can invite teachers/students, approve and suspend?
5. Rules for normal exam: global/section timer, navigate back allowed, exact positive/negative marks, score floor or negatives, max attempts, expiry/late/offline policy, release marks vs solutions, tie/percentile/rank policy, accommodations and disputes?
6. Who owns/licences existing/public question papers and notes? Which content may be reused? Should legacy individuals keep personal accounts/data separate (recommended) or explicit migration needed?
7. Exact MVP: secure tests + batches + basic assigned notes first (recommended) or paid video courses must launch at same time? Course completion/certificate criteria?
8. Is manual enrollment/payment confirmation enough for pilot? Who sells content and receives settlement (platform or institute), who pays fees/taxes/refunds? Paid subscription, per-course, institute SaaS, or mixed?
9. What lecture library size, average viewing hours per student, live class size/provider, preferred Bunny/Cloudflare or free public YouTube references? Approve video and storage limits?
10. What is monthly budget for 500 pilot students plus staging, transactional email, video, tax, backups and support? Approximate launch date? Required RPO/RTO and peak examination SLA?
11. Approve private repo, separate development/staging and commercial hosting; provide **authorized correct Supabase connection** or sanitized SQL policy/schema export (never service-role key). No need to share real student rows or secrets.
12. Confirm who reviews/releases production steps and which legacy data must be preserved. We will not merge, deploy, migrate, collect payments, or create a new repo/project until the design has explicit approval.

**STOP — only seven planning Markdown documents created; implementation pending approval.**
