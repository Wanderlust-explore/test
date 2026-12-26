# 03 · Database, relationships, RLS and migration plan

**Proposal only.** This is a logical data design, not a runnable migration. Read `../supabase/schema.sql` and ten incremental scripts; no live database access. Do not execute these designs until approved and implemented/tested on isolated development/staging.

## A. Existing schema and committed RLS audit

| Table (schema.sql lines) | Existing policy and constraints | Decision |
|---|---|---|
| profiles 13–18, 231–270 | Auth UUID FK, own select/insert/update; trigger uses display name/avatar metadata. RLS enabled. No institute or role. | Reuse identity concept; profile self-edit safe fields only, roles separate. |
| papers 23–45, 174–188 | text user_id, global public select or owner; owner insert/update/delete. Whole raw_json, not column-protected. | Legacy personal content stays separate. New exam and question version tables, private keys, curated public metadata. |
| attempts 50–71, 190–198 | Own select/insert/update by text user_id. Paper FK cascade. Score and completion writable by client. | Replace ranked exam path; legacy attempts unverified, no ranked import. |
| attempt_questions 76–88, 200–209 | Own read/insert through attempt owner; no update policy, no unique attempt/question; question_id is not version FK. | Split assigned question reference, answers and server scoring; unique per item; transactional writes. |
| bookmarks 93–104, 211–219 | Own read/insert/delete, unique (user_id,paper_id,question_id); no ownership FK to application question. | Reuse concept for private bookmark only, enforce entitlement and same-tenant item version. |
| mistakes 109–139, 221–229 | Own read/insert/update; correct answers and solution stored, 7-day cron deletes after inactivity. | Personal SRS separate; populate official review only after solution release, separate academic retention. |
| reviews 144–160, 275–279 | Own select/insert policies; baseline **does not enable RLS** on reviews at 167–172. add_spaced_repetition.sql:39 enables RLS. FK mistake_id cascade but no owner consistency constraint. | Baseline/upgrade discrepancy. RLS enable, least-privilege, composite FK, caller verification, test against real grants in staging. |
| notes 460–508 | Own CRUD, parent FK on id alone with cascade; various JSON/text types; no assignment memberships. | Reuse editor/model adapters; separate institute documents vs personal artifacts. Retain history and permissions. |

Functions in baseline: profile signup trigger; `calculate_next_review`, `get_due_reviews`, `get_review_stats` SECURITY DEFINER at lines 286–432 and repeated in `add_spaced_repetition.sql`. Definitions accept caller-provided IDs and don't show ownership checks or narrow EXECUTE grants. No live exploit testing or claim of actual grants. Prefer SECURITY INVOKER plus RLS; privileged operations deliberately isolated, fixed search path, narrow EXECUTE grants, validated auth/tenant/input. `calculate_next_review` updates nonexistent baseline mistakes.updated_at, stats expression needs test. `delete_expired_mistakes` is definer with fixed path, PUBLIC execute revoked, daily cron removes inactivity >7d; not suitable for academic audit retention. Legacy .env filename tracked; no content reviewed.

## B. Design decisions

- Keep platform users in Supabase auth.users; `profiles` minimal global identity, private by default; scoped directory projection inside institute. An institute is tenant. Membership and roles resolved in DB, never inferred from client storage or editable user_metadata. `platform_roles` protected and separate from tenant roles.
- One DB per environment, shared schema per tenant. Every tenant-owned row has non-null `institute_id UUID`. Use immutable UUID PK IDs; composite UNIQUE(institute_id,id) and explicit composite FKs for every relation to tenant-owned entity. For example a lesson FK (institute_id,section_id) -> sections(institute_id,id) and answer FK (institute_id,attempt_id,item_id) -> attempt_items(institute_id,attempt_id,id). A UUID guess must not bypass tenant checks. User FK refers to auth/profile or tenant membership via (institute_id,user_id).
- Timestamps UTC timestamptz, presentation in institute timezone; decimal numeric marks and integer minor currency units (paise), not float. Consistent created_at/updated_at, actor, status, version, archived_at; immutable published records and event history. Don't cascade-delete official attempt/payments/certificate history; archive, restrict deletes, use privacy/legal retention workflow.
- Choose normalized tables for mutable institutional records and immutable snapshots; JSONB only bounded rich content, import metadata, scorer rule parameters, typed event payload. Never put keys and learner-facing content into same exposable JSON. Dedupe/uniqueness enforced at database.
- Authenticated caller identity from verified JWT auth.uid(), not request user field. Membership status and assignments checked each request; role changes immediately deny old member sessions by DB membership lookup. Platform super admin separate, with aggregate operational visibility, not all content access.
- Global master taxonomy optional (platform-managed exams/subjects); institute-specific taxonomy rows needed, do not hard-code coaching type names. No unbounded global reads for institutional content.

## C. Proposed logical catalog

Notation: tenant tables inherit institute_id, UUID id, created/updated, actor, status where appropriate; listed keys are in addition. "New" refers to separate product DB, not alter current data. RLS families in section D.

### Identity, org, academic structure

| Table | Core fields/relations / constraints | RLS family |
|---|---|---|
| profiles | auth user id PK, display name, avatar object, preferences; avoid email duplication; directory projection scoped | ID |
| platform_roles | user_id UNIQUE, super_admin role, granted_by, valid interval; bootstrap from controlled operator process | PLAT |
| institutes | id, slug UNIQUE, name, status pending/active/suspended, region/timezone, owner_user_id, branding; exactly one active owner membership; owner transfer atomic | INST |
| institute_memberships | (institute_id,user_id) UNIQUE, role owner/admin/teacher/student, status requested/invited/active/rejected/suspended, approved_by/at; role grant/revoke event | MEM |
| institute_invitations | typed target email/role/batch, hashed expiring single-use code, inviter, state; never expose raw code/list to other students | MEM |
| batches | institute, name/code UNIQUE within tenant, exam taxonomy, start/end, capacity/state | TEACH |
| batch_teachers | batch+membership, unique, active dates; only teacher membership | TEACH |
| batch_enrollments | batch+student membership, status/start/end, enrollment source, unique active tuple; history for re-enrollments | ENR |
| subjects, topics | institute-specific codes, names, optional approved global taxonomy ID, parent hierarchy | TEACH |
| audit_events | actor, institute, action, object type/id, request ID, minimal before/after metadata, reason/timestamp; append only | AUD |

### Bank, tests, execution and results

| Table | Core fields/relations / constraints | RLS family |
|---|---|---|
| questions | stable item id, author, subject/topic, difficulty, source/license, status, latest version | BANK |
| question_versions | question FK, version unique, stem, sanitized rich media asset refs, language, type (MVP single MCQ), content hash | BANK |
| question_options | question_version FK, stable option UUID, position unique, label/text/media; no correct flag | BANK |
| private.question_keys | question_version unique FK, correct option ID must belong to version, rubric/solution; reviewed_by; no exposed schema or browser grants | KEY |
| import_jobs, import_rows | uploader, immutable file hash, mapping version, schema type, row number/hash/errors, counts/state, committed version refs; unique tenant idempotency key | BANK |
| exam_series | title/catalog, exam type, publication, schedule/time zone, access policy | TEACH |
| exams | series FK, title, draft/version ref, max attempts and policy ref | TEACH |
| exam_versions | exam FK + monotonic version, immutable published metadata, duration seconds, opens/closes, result release policy, scoring/ranking rules, published_by | BANK |
| exam_sections | version FK, order unique, name, duration optional, navigation/pause rules | BANK |
| exam_items | section/version FK, question_version FK, position, marks/negative marks numeric(10,3) with bounds, item-level policy; one canonical order | BANK |
| exam_assignments | explicit FK to exam or series and approved batch/entitlement; typed link tables e.g. exam_batch_assignments, exam_series_batch_assignments; effective duration | ENR |
| exam_attempts | exam_version FK, student membership, attempt_no, state created/in_progress/submitted/scored/voided; server starts/deadline/submitted_at; lease/revision; unique version/user/attempt_no | ATT |
| attempt_items | immutable exam_item/order snapshot, option order/opaque IDs validated on server, same tenant+attempt; no key | ATT |
| attempt_answers | attempt_item FK, selected option + optional typed value, review/visited flags, server save_at/revision, optional client time telemetry, UNIQUE(attempt,attempt_item); append change history only if required | ANSW |
| attempt_events | start/resume/save/submit/expire/server timestamps, bounded metadata (not unnecessary surveillance), idempotency key | AUD |
| attempt_results | attempt unique + score revision, effective scorer version, total/max/counts, finalized_at, release state; no client writes | RES |
| result_items | result_revision + attempt_item, awarded marks, outcome; solution payload generated only when authorized | RES |
| ranking_snapshots, ranking_entries | version + cohort + policy + cutoff, result FK/revision, rank, score, total cohort, percentile; unique (snapshot,user) | RES |
| result_reviews | dispute, reason, item/attempt scope, admin/scorer decision, revised result and audit | RES |

### Learning content, assignment, progress

| Table | Core fields/relations / constraints | Family |
|---|---|---|
| courses, course_versions | stable identity, instructor, subject, catalog visibility; immutable version + draft lifecycle | CONTENT |
| course_teachers | course+active teacher membership unique | TEACH |
| course_sections, lessons | course_version→section→lesson positions unique; lesson type video/pdf/text/quiz/live; explicit type FK or relation table, prerequisites | CONTENT |
| lesson_revisions | lesson FK/version, sanitized structured body/media/text, completion rule/version | CONTENT |
| assets | institute, private object key, size/hash/MIME, scan/publish status, video provider asset id where applicable, licensing/download policy | FILE |
| notes, note_versions | institution-authored note + immutable ordered version, structured body, safe asset refs; personal notes separate | CONTENT |
| note_student_assignments | note_version, member/student, optional starts/ends | ENR |
| note_batch_assignments | note_version, batch FK | ENR |
| note_course_assignments | note_version, course/version FK | ENR |
| note_series_assignments | note_version, exam_series FK | ENR |
| course_enrollments | course/version + active membership, source entitlement, started/ended/completed, status | ENR |
| lesson_progress, learning_events | course_enrollment/lesson FK, last position, completed_at, approved completion rule; unique enrollment+lesson; idempotent events | PROG |
| certificates | course enrollment, course version, requirements version, issued_at, issuer, unique random verification code, status revoked/issued | CERT |
| ebooks | edition/version, license, asset, audience and download policy | CONTENT |
| reading_progress, personal_artifacts | personal membership-scoped reading location, private notes/plans/whiteboards/cards, schema version and safe payload; user-only by default | PROG |
| question_bookmarks, review_mistakes, review_events | membership-scoped item version, after permitted release, due schedule/event, unique item/member; avoid duplicate full key copies | PROG |
| live_sessions | course/batch, scheduled start/end/timezone, provider meeting ID, meeting host, state; join link generated after check | CONTENT |
| attendance_events | live_session/member, provider_event unique, check-in/out, kind, aggregate attendance | PROG |

### Commerce, notifications, reporting

| Table | Core fields/relations / constraints | Family |
|---|---|---|
| products, product_prices | institute or explicitly separate platform SaaS catalog, product kind course/series/bundle/subscription, price minor units/currency/tax version, validity | COM |
| product_course_items, product_series_items, product_ebook_items | explicit product/content FKs with same tenant; avoids polymorphic orphan/leak; bundle items | COM |
| orders, order_items | membership/purchaser, immutable quoted price/qty/tax, provider order ID UNIQUE, status, idempotency | COM |
| payments, refunds | order FK, provider payment/refund IDs UNIQUE, paid/captured amount/currency, status/event; append financial history | MONEY |
| private.payment_webhook_events | provider account/event ID unique, verified receipt hash, event status/retry, encrypted/minimal payload/audit | KEY |
| subscriptions | member or institute customer (separate platform SaaS billing scope), plan version, provider reference, term/grace/cancel/status | MONEY |
| entitlements | membership + explicit resource typed link (course_id/series_id/ebook_id or separate child tables), source enrollment/order/subscription, valid_from/until, revoked_at; unique effective grant/source | ENR |
| notifications, preferences, delivery_outbox | member/institute, message/template, read_at, opt-in channel, job key unique/status/retry; private destinations, no secrets client-side | NOTIF |
| institute_daily_metrics, batch_metrics, exam_item_metrics | tenant/date/resource key, server aggregate counts and version, redacted small cohorts | REPORT |
| platform_usage_daily | tenant and plan-level counts only where possible, limit billing exposure, no personal grades | PLAT |

## D. RLS and permission policy design (all tables covered)

Use explicit grants by roles `anon`, `authenticated`, narrowly privileged server execution; enable RLS on every exposed table including join tables. Distinguish exposed Data API table grant from RLS. An authenticated policy requires both tenant membership and domain entitlement/assignment. All unspecified actions deny. Definitions below are logical, not deployed SQL.

| Family | Student | Teacher | Institute admin | Owner | Super admin | Mutations |
|---|---|---|---|---|---|---|
| ID | self profile only | own profile + necessary scoped directory | institute member directory fields only | same | own; operational directory minimal | self safe-profile columns, server invitation directory; not role |
| INST | active institute limited metadata | same | current tenant settings limited | own tenant settings + transfer request | create/approve/suspend metadata | trusted admin operation; ownership transactional |
| MEM | own membership/status | own + assigned roster projection | own institute roster, approve/student/teacher within ceiling | manage admin & teacher/student, transfer | platform role separate; no routine roster access | invite/approve/change role via authorized server; no self elevation |
| TEACH | assigned/enrolled published read | assigned scope read/draft write | tenant read/manage | same | aggregate only | teacher assigned draft; admin publish/batch manage; archive no history deletion |
| BANK | no raw bank or draft access | assigned/owned bank item draft; approved teacher may review private keys through controlled endpoint | tenant academic oversight | same, if academic capability | none by default | trusted version publish/import; keys separately authorized |
| KEY | none | authorized author/reviewer endpoint only for own scope | scoped reviewed access where needed | same; finance events restricted | no routine access | private schema; service/controlled RPC only, no anon/authenticated direct grants |
| ENR | own status and permitted assignment/effective entitlement | assigned roster only | enroll/revoke tenant membership | same | operational aggregates | controlled transactional assignment grants; validity verified on each protected read |
| ATT/ANSW | own current attempt and eligible keyless payload; save own answers via RPC only | no real-time answer spying; post-release authorized cohort | authorized audit after close | same | none | server start/save/submit/expire; no client score or deadline writes |
| RES | own released result; anonymized opt-in leaderboard | assigned batch results after policy release, scoped cohorts | own institute report/policy | same | metrics only | scorer and authorized revision workflow only |
| CONTENT | publicly approved preview or active entitlement | assigned draft, publish by policy | tenant content manage | same | catalog governance only | teacher drafts; admin authorized publish; private asset access separate |
| FILE | permitted object after membership+entitlement | authorized asset draft upload/read, own scope | tenant assets | same | abuse review by approved access | scoped upload URL + scan; protected signed downloads, no generic list |
| PROG | own private artifact/progress | assigned student course summary, not private notes | cohort reports, not personal artifact contents | same | aggregates | student safe artifact fields; progress events validated through RPC |
| CERT | own issued certificates, public limited verify by random code | assigned student status after release | own institute issue/revoke | same | none by default | server eligibility check, immutable issuance and revocation |
| COM | published offers, own order history | none unless distinct role | catalog/pricing where assigned, own tenant order summary | billing oversight | SaaS billing metadata only | server price snapshot/order create; no client-set totals |
| MONEY | own receipt/subscription only | none | restricted finance scope | finance under explicit policy | platform SaaS billing only | verified provider events, refund permission + idempotent reconciliation |
| NOTIF | own notifications/preferences | scoped permitted message actions | tenant templates/broadcast limits | same | platform operational broadcast | authorized event outbox; self mark read and preference |
| AUD/REPORT | own history / permitted anonymized aggregates | assigned cohort summary | scoped audit/report | same | platform aggregate audit only | server append/materialize, no client edit/delete |
| PLAT | none | none | none | none (unless separate platform role) | MFA + audited platform control | server-only privileged grant/bootstrap, separate approval |

Policy conventions:
- `active_member(i)` derives from `auth.uid()` and current membership rows. Helper should not allow arbitrary caller identity; nonrecursive private implementation with fixed search path, narrow grants if definer necessary. Test RLS recursion. `can_teach(i,batch/course)`, `is_entitled(i,resource)`, `owns_attempt(i,attempt)` all verify relationships same tenant/status/release. Anonymous only safe published catalog projection and token-based certificate verification; never raw tables containing keys or personal data.
- SELECT policy has tenant predicate + role/resource predicate; inserts require WITH CHECK, updates both USING and WITH CHECK. Restrict columns via grants or RPC; never rely on RLS filter alone to prevent role/score mutation. Views use security_invoker (where supported) or private tables with narrow safe RPC returning allowed fields. Avoid `SELECT *` on mixed-trust tables.
- Storage: private buckets by purpose, object path tenant/type/UUID, object metadata validates scoped DB record; short-lived signed URLs after access check, no tenant-wide listing and no public signed URL cache. File deletion audited; published assets referenced by versions immutable. Don't allow MIME spoofing, unsafe filenames, unlicensed or unscanned content.
- Admin service key outside browser, minimal functions, verify JWT and scope before privileged call, user impersonation disabled by default. Dedicated support break-glass if needed later: ticket, reason, time-bound owner approval + audited read-only, never hidden backdoor.
- Explicit tests: anonymous, student A/B same institute, teacher assigned/unassigned, admin, owner, other tenant same roles, suspended/revoked member and super admin. All read/create/update/delete/RPC/storage/exports with crossed IDs; ensure unauthorized rows not leaked through count, unique errors, search, joins or cache. Verify direct API cannot write score/roles/currency, access keys, change institute_id or link a different tenant FK. Use synthetic staging data only.

## E. Attempt transaction and score lifecycle

1. Start endpoint locks eligibility + max-attempt row, checks active membership, version and entitlement/window. Create exactly one attempt per idempotency key, server start and deadline = min(allowed time incl approved accommodation, exam close according to explicit policy). Store immutable version, item/option permutation. Return attempt ID, server time/deadline, safe item fields only. No answers/solutions, even placeholders indicating correctness.
2. Autosave changed answers in one bounded request (e.g. every 5–10s or on navigation), verify current server time < deadline, item belongs to attempt, selected option belongs to version, membership active, expected answer revision/lease. Atomic upsert + server ack. Duplicate requests return same revision; stale conflict clearly reported. Server time authoritative; client time advisory. Online official exam required; no late offline answers trusted.
3. Resume requires same member, retrieves approved attempt and last acknowledged revision plus deadline and safe content. Multi-tab/device policy default one active writing session; lease transfer explicitly, no time reset. Resume after deadline returns finalization status.
4. Submit/expiry use same transactional finalizer with row lock, state check, idempotent request ID, cutoff and existing acknowledged answers; stale writes refused. Scheduled worker finalizes due rows in bounded locked batches, plus opportunistic on-read. Score from locked version and private answer key; add awarded positives, subtract configured penalties, unanswered 0, choose clamp/floor policy before publish. Decimal math, validate counts, no client-supplied correctness. Store result + per-item result atomic; outbox for analytics and notifications. Return stable result ID. Repeated submit returns existing result.
5. Release independently (immediate score vs detailed solutions after window; decide with owner). Ranking uses unique finalized eligible attempts per cohort/version, rank tie policy (recommend equal score shares rank; next rank skips; no private identity leak), percentiles defined at cohort close. Disputes create immutable correction revisions and re-rank auditable snapshot. No score rewrite by teachers.

## F. Index and scale plan

- Every FK and RLS predicate should have suitable index: memberships(user_id,institute_id,status), institute_memberships(institute_id,role,status), batches(institute_id,status), enrollment(institute_id,batch_id,status,user_id), teacher assignment full composite. Questions by (institute_id,subject_id,topic_id,status), search via GIN tsvector/appropriate locale, avoid unindexed JSON scanning. Versions UNIQUE(institute_id,question_id,version), course_section/lesson unique ordered composite.
- Attempts UNIQUE(institute_id,exam_version_id,user_id,attempt_no), partial (deadline_at) WHERE state='in_progress' for expiry worker, (institute_id,user_id,started_at DESC) history, unique attempt answer and idempotency keys. Results (institute_id,exam_version_id,score DESC,finalized_at,id) and ranking snapshot/cohort indexes. Index release and entitlement validity, file key uniqueness, payment provider IDs, outbox(status,next_try_at) partial, audit(institute_id,created_at DESC), report unique natural key.
- Keyset pagination on bank/history; no client full-exam-library raw JSON fetch, no per-answer refetch flood; load test indexed membership policies with realistic data and `EXPLAIN ANALYZE` on synthetic test dataset. DB connection pool, short transactions, batch statements, queue backpressure, bounded retries; realtime optional for notifications not exam-clock truth. At growth consider partitioning large attempts/events by time or tenant with integrity-safe constraints and archive, materialized aggregate views via server, read replicas only after evidence.
- Data lifecycle: keep audited academic results and immutable version as contract requires; retention policy by data category, backups tested, personal practice delete/export separate, consent/legal/guardian considerations, anonymize/rank purge as appropriate; no seven-day blanket deletion. Never log JWT, raw key, full answer, payment PII. Test restore + reconciliation of counts, scores, order ledger etc.

## G. Migration and cutover (approval required)

0. Freeze current Study Hub behavior; confirm source and public status, coordinate authorized backup/credential review privately. Obtain sanitized live database schema, applied migration list, grants, functions, RLS flags/policies, Storage metadata/policies, auth configuration/mailer, approximate row counts (not real student rows). Do not run existing scripts again.
1. Create new private repo and isolated dev/staging Supabase project when approved. Timestamped migrations from empty DB with version history; baseline identity/institute/role constraints and default deny, negative tests. Separate dev/staging/production config, data seed two fake institutes and roles. No legacy user rows required.
2. Build tenant academic schemas, importer and server exam execution in staging. Migration tests empty database and prior migration version, RLS coverage automated per table, validate FK/constraints and query benchmarks.
3. If approved, legacy migration tool exports only explicitly consented content and types; map owner+legacy id -> new UUID via import mapping/staging table; resolve rights and duplicates. Do not silently assign personal notes to an institute or reuse public answer keys as protected exams; imported old graded attempts marked legacy_unverified and excluded from ranks. Profiles invite users/create membership without copying password hashes/session; content counts, hash, parent relationships, balances (if any), orphan and tenant boundaries verified. No real data copy without consent/approval. Keep old repo/site/data readable; rollbacks by disabling new app/invite, not destructive down migration.
4. Stage rehearsal + owner signoff: backup/restore, outage, cross-account, rank correctness, report counts, restore and rollback plan. Start limited pilot, no DNS/deploy switch until launch gate. Never rerun baseline against production; separately approve each live migration, audit and reversible schema rollout. Old data retained under policy; decommission only explicit decision.

Reference: [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [Data API security](https://supabase.com/docs/guides/api/securing-your-api), [Storage access](https://supabase.com/docs/guides/storage/security/access-control), [Functions](https://supabase.com/docs/guides/database/functions). 
