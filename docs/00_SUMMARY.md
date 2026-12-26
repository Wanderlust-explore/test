# Study Hub → Coaching Institute Learning Platform
**Architecture decision brief · analysis only · 26 December 2026**

**Evidence baseline:** [Wanderlust-explore/test](https://github.com/Wanderlust-explore/test/tree/f6b9e370e36daa89853c7a9ab77bb4b61c9709a1), branch `nehal` from `main`, commit `f6b9e370`. Source, baseline SQL, ten incremental SQL files, maintained `documents/` guides, and earlier planning reports reviewed. The same source passed TypeScript and production Vite build in the preceding setup with dummy client settings. Neither those builds nor this analysis verify the live deployment/database. The connected Supabase account did not expose the Study Hub project; no database connection, SQL execution, schema change, credential retrieval, or deployment was attempted.

## Executive recommendation

Build a **new private commercial repository and a separate Supabase development/staging project**, using Study Hub as a reference and selectively porting its useful React components. Keep the present public repository, personal-study users, data, deployment and normal learning features working independently. These seven documents live on the planning branch of the original repo; creating the new product is a later approval.

The current product is a flexible, local-first study workspace, not an institute LMS. Its exam interface, authoring/import, planner, notes/book reader, offline UI, flashcards, mistakes and analytics are a valuable starting point. Its security architecture, however, trusts the student browser to compute exam scores and downloads the full answer-bearing paper. Personal ownership is not tenant isolation. Commercial exams, paid access and institute management cannot safely be layered on top of that model by merely adding a role column.

| Decision | Recommendation and why |
|---|---|
| Initial product | B2B coaching institute platform; one pilot institute, all five roles with minimum necessary permissions, and a complete student test path; prove second-institute isolation in staging before accepting real students. Do not chase every Udemy/Coursera feature at once. |
| Frontend | Retain React, TypeScript, Vite and theme components; create clear Student, Teacher, Institute and Platform portals in one web app initially. Responsive mobile-first/PWA for study tools. |
| Backend | Supabase Auth, PostgreSQL, Storage, narrow RLS-protected APIs, transaction-based exam scoring and entitlement writes; Edge Functions for trusted orchestration, payment webhook, invites and video tokens. Server is source of truth. |
| Isolation | Shared database with explicit institute scope on every instructional/business record; global user identity plus institute membership; composite foreign keys, deny-by-default policies, strict platform roles and audit trails. |
| Exams | Server-issued immutable exam version + clock + opaque option IDs. Keep answer keys separate and inaccessible until authorized result release. Recover safely from lost network; rank only server-finalized attempts. Personal offline practice is a distinct mode, never a ranked exam. |
| Course content | Hierarchical published, versioned courses with separately assigned entitlements, not arbitrary note parent IDs. Preserve rich note reader and whiteboard for safe learning content. |
| Video | Free public YouTube references only (not a paywall or protected content host). Paid lectures via short-lived authorized signed playback from Bunny Stream or Cloudflare Stream; benchmark India network/cost first. |
| Hosting | Existing GitHub Pages is fine for eligible personal/educational site only; commercial SaaS should use Cloudflare Pages/static assets or comparable commercial host with separate API. |
| Payments | Start with institute-confirmed/manual enrollment, if a pilot can tolerate it. Then compliant hosted checkout and verified webhooks; no browser-trusted prices or payment success. Decide merchant of record and refund policy first. |

## Biggest risks

1. **P0, assessment integrity:** current paper payload includes answer keys and solution; browser scoring and student-writable attempt records are valid for self-study but unacceptable for paid rankings. Replace the trust path before instituting ranked tests.
2. **P0, access isolation:** repository SQL models personal ownership, not coaching membership. Fresh schema and migration differ for reviews RLS. Privileged review functions require caller/ownership validation; browser caches and offline sync are not isolated by account. Treat as source findings requiring controlled verification, not claims of live exposure. Do not put real student records into the new platform until tested.
3. **P0, data and credentials:** public repo has tracked environment filename and historic security warning docs; no values inspected and no assertion of a current leak. Owner must privately validate key types, historical exposure and rotation, then use only client-publishable values in public builds. Keep private answers, customer data, provider secrets and test fixtures out of Git.
4. **P1, peak load:** one national mock can generate more simultaneous writes than thousands of casual logins; plan batched autosave, idempotent submit, queues, indexes and measured concurrency, not MAU alone.
5. **P1, cost and legal:** free data plans and public video are not a durable paid content business. Actual monthly delivery, payment fees, licensed question banks, minor/student privacy and institute contracts determine viability.

## Pilot-first financial view

Illustrative model, not a quote: a single paid production Supabase project starts near $25/month before additional usage. At 500 monthly active students budget about $25–30 platform DB/API, plus $10 if a separate Micro staging project is in the same paid organization. Video-heavy use can dwarf this: two hours per student per month and 100 hours stored produces roughly $90/month on Cloudflare Stream or ~$18/month on Bunny standard Asia under stated bitrate/storage assumptions. At 50,000 active students, database cost is driven by storage, egress and exam concurrency; protected video delivery is the largest variable. See [04_ARCHITECTURE](04_ARCHITECTURE.md) for explicit 500/5k/50k calculations and sources.

## Decision gate

Read these documents in order: [current project](01_CURRENT_PROJECT.md), [gap matrix](02_GAP_ANALYSIS.md), [data design](03_DATABASE.md), [architecture and costs](04_ARCHITECTURE.md), [roadmap](05_ROADMAP.md), [suggestions](06_SUGGESTIONS.md). The plan intentionally does not implement anything.

**Questions for approval (recommended defaults in parentheses):**

1. Is the product B2B institute-only first, or a direct-to-student marketplace too? (Institute first; marketplace later.)
2. Does Owner mean the owner of each institute, with Super Admin a platform operator? (Yes; separate platform and institute roles, no universal owner data access.)
3. Which first exam/batch and expected peak simultaneous test takers? (One pilot exam, MCQ, 100 questions, 100 simultaneous, two institutes in staging.)
4. Do students self-register and wait for institute approval, join by invite, or both? (Invite first; approved requests optional.) Do minors participate?
5. For timed tests: exact negative marking rules, allowed attempts, section rules, deadline/disconnection policy, result/solution release and rank tie rules?
6. Which existing notes/questions may be copied and who owns them? Preserve personal Study Hub separately; no migration until ownership is validated.
7. Do institutes pay SaaS fees, do students buy subscriptions, or both? Who is merchant of record, who bears processing/refunds/tax, and is manual enrollment sufficient initially?
8. Is paid video required from the first pilot? What is the lecture library size, expected watch hours/month and whether unlisted videos are acceptable only for free teasers?
9. Budget ceiling including hosting, transactional email, video, support, backups, GST and contingency? Can we create private repo and isolated staging when approved?
10. Please connect the actual Study Hub Supabase project (or provide a sanitized schema/policy export, never a service-role key). Confirm data residency, retention and privacy constraints.
11. Should we preserve current UI themes and public brand, or select a separate commercial brand/domain?

**STOP:** awaiting answers/approval. No code/schema/live-data changes in this phase.
