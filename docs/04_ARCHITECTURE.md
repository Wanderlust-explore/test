# 04 · Target architecture, security, media, commerce and operating cost

**Analysis only; proposed decisions.** See [current project](01_CURRENT_PROJECT.md) and [data model](03_DATABASE.md). No changes authorized yet. Pricing and provider limits checked against official sources on 26 Dec 2026; estimates are planning assumptions rather than price guarantees. No live Study Hub project accessible.

## 1. Recommended system and boundaries

Create a new private repository when approved, selectively porting Study Hub source via review (verify code/content rights). Retain the current personal/guest app separately. Use modular monolith (not microservices), Vite/React/TypeScript, shared theme tokens, accessible components; lazy route chunks. Single commercial web app with public landing/catalog, Student Workspace, Teacher Studio, Institute Admin/Owner Console, Platform Super Admin. Separate route layouts with capability context; UI cannot authorize APIs. Institute selection may be URL slug or validated subdomain; server derives permitted institute from authenticated membership, not URL alone. Start on path-based tenancy, custom domains later.

```mermaid
flowchart LR
  B[Student / Teacher / Admin browser]
  CDN[Commercial static site CDN]
  AUTH[Supabase Auth / verified identity]
  API[Data API: RLS-safe reads]
  EF[Edge Functions: sensitive actions]
  DB[(Postgres / tenant RLS / atomic RPC)]
  PRIV[(Private answer keys / payment events)]
  FILE[Private object storage]
  V[Protected video provider]
  PAY[Hosted checkout provider]
  Q[Jobs / outbox / scheduled finalizer]
  B --> CDN
  B --> AUTH
  B --> API
  B --> EF
  API --> DB
  EF --> DB
  DB --> PRIV
  EF --> FILE
  EF --> V
  B -->|short-lived player token| V
  B --> PAY
  PAY -->|signed webhook| EF
  Q --> DB
  EF --> Q
```

**Trust contract:** public assets and safe catalog projections can use CDN. Authenticated reads use scoped JWT and RLS, not service key. Privileged functions derive actor from verified auth, check membership/role/assignment/entitlement, pass typed parameters into DB transaction. Server-only secrets and private key data must not be built into Vite/HTML, exposed APIs, browser storage, service-worker cache, telemetry or export. Keep frontend read/API adapters small and strict typed DTOs. Server result release check applies to every endpoint (including bookmarks, search, review, export and question media). No "hide in UI" security.

## 2. Roles and permissions (RBAC + resource-based enforcement)

Roles are proposed, not observed in current app. Owner = **institute owner**, Super Admin = **platform operator**. An account can be teacher in Institute A/student in B, but all requests have one validated tenant context. Owner is not a platform super admin. Platform operators should not have automatic access to private student or instructor data. See full table-by-table policies in [03_DATABASE](03_DATABASE.md).

| Capability | Super admin | Owner | Institute admin | Teacher | Student |
|---|---|---|---|---|---|
| Create/approve/suspend institute and plans | Yes | Apply | No | No | No |
| Configure institute branding/settings | Platform limits only | Own | Delegated own | No | No |
| Transfer institute owner | Audited recovery only | Own, reauth, recipient accepts | No | No | No |
| Invite/promote institute staff | No routine access | Own, no platform role | Teachers/students, not owner/admin promotion | No | Join/request |
| Approve memberships, batches, enrollments | No routine access | Own | Own | Assigned roster read; request only | Own requests/status |
| Manage question bank and tests | No | Own if academic authority | Own publish/review | Assigned scope draft/revise | Keyless assigned test only |
| Course/notes authoring | No | Own | Own publish/assign | Assigned draft and permitted assignments | Assigned content/read, own private notes |
| Start/save/submit test | No | As own enrolled student only | Same | Same | Own eligible attempt only |
| Released results and ranking | Aggregate platform usage only | Own institute | Own | Assigned batches only | Own and anonymized released leaderboard |
| Adjust official scoring | No | Request or designated approver with audit | Approved correction via server | Dispute/request | Dispute/request |
| Payment settings, refunds | Platform SaaS billing only | Authorized own finance | Delegated finance permissions, not automatic | No | Own purchase/receipt/refund request |
| Export reports | Aggregates | Own | Own, scoped | Assigned classes without unrelated PII | Own |
| Support access | Ticketed, consented, time-bound, audited, no default cross-tenant privilege | Approve request | Request | Request | Request |

Enrollment and roles checked separately. Signup records profile, not privilege. Invite codes one-use, hashed and expire; email verified, admin/teacher approval and accepted invite; self-register creates pending student request only. No arbitrary role selector trusted by DB; no authorization from editable raw user metadata. Require MFA for super admin/owners and privileged financial/role changes; least privilege administrators. Password recovery uses generic response, approved redirect, PASSWORD_RECOVERY set-new-password workflow, token/session lifecycle, reauth for sensitive actions. Scope cache / IndexedDB by environment + authenticated identity + tenant, clear private cache/session on sign-out, check revoked access on reconnect. Guest mode exclusively public demo/practice, no fallback to privileged screens when server auth unavailable.

## 3. Modules and server contracts

| Module | Client responsibilities | Trusted backend responsibility |
|---|---|---|
| Identity/tenancy | Auth form, recover, tenant chooser, role-aware navigation | Auth, verify claims; Edge invite/approve/transfer/suspend. Transaction validates role ceiling and active membership. |
| Academic | Batch roster, import preview, student invitations | Batch/enrollment RPC; authorize seat/scope; atomic create/enroll, activity log. |
| Question bank | Editor/preview, JSON/CSV mapping with sample rows, error review | Upload staging private; bounded import validation/dedup/versioning, canonical key separate, publish approval. Do not process giant files synchronously. |
| Exams | Palette, per-section countdown, accessibility, network status, local buffer only of keyless answers | start/save/resume/finalize APIs + DB transaction; authoritative clock/lease/revision/nonce; reject stale/late, scheduled expiry and versioned scorer. See database section E. |
| Results | Render summary, analysis and policy-authorized explanations | Release gate for every result/solution, calculate cohort rank, stored correction revision, aggregate report. |
| Notes/course | Reuse readers, templates, editor and drag/drop, explicit draft and preview | Course version/sections/lesson write workflow, note assignments target member/batch/course/series and release rules. |
| Media | Upload UX via scoped upload URL, licensed PDF/eBook reader, embedded public video | File scan/approval, signed token endpoint after entitlement, provider callback verify. |
| Progress | Record lesson events and play position; offline personal study separate | Idempotent event validation, server progress/quiz eligibility for certificate, revocation and verification code. |
| Commerce | Catalog, order summary, hosted checkout, status UI | Price snapshot and order create; verify signed webhook/provider status; transactional entitlement grant/refund, reconcile. |
| Live classes | Calendar/schedule, enter class; recordings | Authorize external meeting join, token where available, attendance receipts; protected recording pipeline. |
| Notifications/reporting | In-app notification feed, preference controls, paginated stats | Private outbox/queue, event dedupe, rate limits, signed export links, aggregation/redaction. |

### Edge Functions vs database RPC

Static frontend cannot be trusted with server secrets or decision-making. Edge Functions are required where server secrets/external API calls or hardened request orchestration are needed; pure relational transaction correctness belongs in Postgres RPC (called via authenticated Edge Function or tightly granted direct RPC after testing). Proposed functions:
- `invite-member`, `approve-membership`, `transfer-owner`, `suspend-member`; verify actor/membership/MFA first, Auth admin API secrets server-only. No sharing a global service credential with browser. DB transactions and compensation if auth invitation fails.
- `bank-import-init` / processing worker, `publish-exam`, `publish-course`: upload/mapping/job state and role checks; DB validates versions, file status, rights. Escalate long parse/scan into jobs/durable worker, never a huge Edge request.
- `start-attempt`, `save-answers`, `resume-attempt`, `submit-attempt`: wrapper validates JWT/DTO, rate-limits and invokes transaction; scoring function in private DB uses immutable version and keys. Scheduled `finalize-expired` batches locked expired rows, idempotency. Answer patches only, no keys from service response. Use server clock, finalizer works without browser. Do not run cron per student.
- `issue-media-token`, `prepare-upload`, `live-join`: check current grants, short-lived token; never expose provider API/signing secrets. Watermark for deterrence where warranted, not full prevention.
- `create-order`, `payment-webhook`, `refund-order`, `reconcile-payments`: hosted payment provider and canonical amount/currency; webhook raw-body signature, provider independent captured status, event idempotency. No user JWT for webhook only provider verification; normal user endpoints verify JWT. Atomic money state + entitlements/outbox.
- `process-notifications`, `issue-certificate`, `generate-export`: queue + scoped permissions, no full unbounded reports in request, no PII in logs or public URLs. Jobs under explicit caps and retry/dead-letter monitoring.

Supabase [Edge limits](https://supabase.com/docs/guides/functions/limits): 256 MB memory, 2s CPU, hosted worker wall 150s Free / 400s paid, request idle 150s. Use async I/O, database set-based operations, durable job status, bounded batches; for sustained CPU-heavy OCR, media encoding, or mass export/analytics use external dedicated worker instead of abusing edge runtime.

### Exam and content design

- MVP single-choice questions, immutable exam version (rules/paper/subject/section/ordering/marking key version), release schedule in UTC. Negative marks choose floor vs allow negatives, blank zero; scoring examples: +2/−0.5, 3 correct/2 wrong/1 blank → 5/12, no extra penalty on blank, invalid option rejected. Use exact decimal math and explicit rule-set, freeze at publish. Later numeric/multiple correct/partial credit separate rubric; do not overclaim CBSE/SSC-specific compliance without published rules.
- Interface shows server-derived timer, palette with labels and colors, section time/lock policy (optional after global timer MVP), answered and marked separate flags, autosave acknowledgement, resume exact attempt across approved device transfer, no time reset. Late items rejected; outage handling predetermined, not client timestamp trusted; timer on background tab is UX only. Show pending scoring and unreleased solutions honestly. Rank by comparable version/cohort; define ties, attempt selection, practice exclusion and percentile denominator. Rank not live while cohort active unless explicitly provisional.
- Public free demos must have no future high-stakes private keys. Student gets question text/options only for eligible attempt. Provide released explanation for that attempt after policy. Protect lesson quizzes if credit/certificate depends on them. No anti-cheat guarantees for remote exams; don't implement invasive monitoring. Question author rights and source metadata mandatory; import licenses, de-duplicate, preview and quarantine.
- Course version: draft -> review -> publish -> enroll/assign version -> lesson sequence -> progress -> complete or expire -> certificate. Versioned lesson resources and release windows, updates create a new version or explicit enrollment upgrade. PDF/eBook source kept private; page viewer supports accessibility, progress, licensed download rules. Allow internal notes attached to section/lesson as reusable revisions. Content archive not destructive delete of active enrollments. Teacher previews what students see.

## 4. Video hosting strategy and terms

| Option | Access, security, UX | Cost and conditions |
|---|---|---|
| YouTube Public | Searchable and shareable; embed only approved content with normal player/branding/controls, visible attribution. | No direct per-minute hosting bill to platform for ordinary public embed; visible YouTube rules, ads/privacy, content rights; external availability. Great for free lessons/marketing. |
| YouTube Unlisted | Anyone with link can view/share, not entitlement-bound; link is visible regardless of UI wrapper; same platform terms. | Similar no direct hosting bill; not protected paid lectures. Don't market unlisted as secure. |
| YouTube Private | Explicit Google-account/email viewers, official help notes max 50 email addresses; cannot scale to students without individually approved accounts. Embedded playback constrained. | Manual administration and platform restrictions; reject for institute-wide lessons. |
| Bunny Stream | Upload owned/licensed content, token authentication/expiry, CDN/hotlink protection, player; optional Enterprise DRM (not absolute), security configuration and playback benchmarking India. | Standard encoding/free, storage and delivery billed; Asia standard $0.03/GB, volume tier starts $0.005/GB subject to delivery tradeoffs; optional DRM base $99/library plus licenses, captions/advanced encoding extra. |
| Cloudflare Stream | Hosted adaptive playback, signed tokens, allowed origins; signed upload, private content, live recording available. Signed tokens are expiring bearer credentials, not magic DRM. | $5/1,000 stored minutes per month, $1/1,000 delivered minutes. Predictable time-based pricing. |
| Object storage only | Private signed object URLs; no built-in adaptive video pipeline; direct file downloadable with token. | Good for licensed PDFs/notes; storage, bandwidth, encoding, playback and security engineering make it poor main video host. |

YouTube [privacy help](https://support.google.com/youtube/answer/157177?hl=en) and [private-sharing limit](https://support.google.com/youtube/answer/9230970?hl=en), [API developer policies III.F.3/G](https://developers.google.com/youtube/terms/developer-policies) prohibit charging users to view embedded YouTube content and interfering with player/ads; normal unrelated login can be permitted. Don't treat unlisted embed behind paid lecture paywall as a workaround. Use licensed original videos with provider that explicitly supports paid content; review terms and agreements before contract. No scraping, rehosting other people's videos, blocking controls or promises to prevent all screen recording. [Cloudflare signed URLs](https://developers.cloudflare.com/stream/viewing-videos/securing-your-stream/), [Bunny security](https://bunny.net/docs/stream/security), [Bunny pricing](https://bunny.net/docs/stream/pricing), [Cloudflare pricing](https://developers.cloudflare.com/stream/pricing/).

Preferred pilot: free public video resources only, free institution content/notes, manually assigned access to secure test series. Paid video pilot use Bunny standard Asia or Cloudflare Stream with signed tokens, validate India mobile buffering/quality/economics. Student requests token with tenant/course/lesson/fresh auth; server checks access/current subscription, issues short TTL token, refresh upon continuation; revoked future tokens denied. Never store signed tokens in public logs/cache. DRM/watermark optional later, no claim that a viewer cannot capture content. For live interactive classes initially use institute's authorized existing Meet/Zoom link/provider, gated join + attendance; vendor seat licensing and recording cost separate, not all classes need integrated broadcasting. No public share of private join links.

## 5. Commerce and security

**MVP** if approved: institute manually enrolls student after confirmed receipt or free pilot. Record evidence and operator; do not claim automatic payment via UPI screenshots. Add real payment gateway only after merchant model approved. Separate institute SaaS subscription (platform invoices institutes) from institute-student course sale (institute merchant or legal approved marketplace split). Do not collect funds for multiple institutes into own account or invent payout architecture; determine provider KYC, agreements, GST/invoice/refund policy, currency and reconciliation with qualified advisers.

Recommended flow: server creates immutable priced order (minor units), hosted Razorpay/Cashfree/etc checkout; browser callback only triggers status check, never grants entitlement. Provider webhook raw-body signature and verified captured amount/currency/order/merchant ID, replay-resistant unique event; lock order and payment event then atomically mark paid, grant exact entitlement and outbox, recover duplicate/out-of-order events from provider API. Refund confirmed event revokes grant according to published policy; cancellation/subscription/grace state and expiry checked by server. No raw card/bank secrets stored. Finance audit and daily settlement reconcile money separately from enrollment. [Razorpay standard pricing](https://razorpay.com/pricing/) currently advertises 2% platform fee + applicable GST for eligible standard transactions; at illustrative 18% GST on fee, ₹1,000 order fee ₹23.60, net before other charges ₹976.40. Rates/merchant offers vary; direct UPI zero MDR is not same as integration zero fee. No payment integration in this analysis.

Security checklist: HTTPS; MFA/short sessions for privileged actors; RLS all exposed tables; least privilege, scoped composite FKs, narrow grants; versioned keys private; public pricing safe DTO; CSP and safe markdown/HTML, isolated rich content; upload limits, file MIME/hash/scan and no executable HTML by default; private Storage objects signed after grant; rate-limit auth/exam start/save/submit/import/webhook with idempotency; cache-safe data; redacted logs; environment-specific secrets and rotation practices; backups/restore drills; audit immutable role/payment/score changes; accessibility; privacy/minor consent, minimal PII, deletion/export/retention policy, licensed content; review applicable law with qualified counsel. Public repo tracked .env metadata and prior alert need owner private review without copying credentials. No production actions applied.

## 6. Hosting and cost model at 500 / 5,000 / 50,000 students

### Vendor limits verified

[Supabase pricing](https://supabase.com/pricing), [database-only cost FAQ](https://supabase.com/kb/faqs/platform/database-only-cost), [billing quotas](https://supabase.com/docs/guides/platform/billing-on-supabase), [compute pricing](https://supabase.com/docs/guides/platform/manage-your-usage/compute), [egress](https://supabase.com/docs/guides/platform/manage-your-usage/egress), [storage](https://supabase.com/docs/guides/platform/manage-your-usage/storage-size).

| Usage | Free | Pro |
|---|---|---|
| Plan | $0; max 2 active free projects, shared CPU and 500 MB memory per cited database-only FAQ; no automatic backups | $25/month per org, $10 compute credit, one Micro ~$10 compute covered; additional/staging compute billed; 7-day daily backups |
| MAU | 50,000 | 100,000; extra $0.00325/MAU |
| Database disk | 500 MB/project | 8 GB/project included; beyond $0.125/GB |
| Files (nonvideo) | 1 GB | 100 GB then $0.0213/GB-mo |
| Uncached / cached egress | 5 GB / 5 GB separately | 250 / 250 GB separately; extra $.09 / $.03 per GB |
| Edge invocations | 500,000 | 2M then $2/M |
| Realtime | 2M messages; peak 200 | 5M messages, peak 500; extra $2.5/M, $10/1000 peak connections |
| Compute | Nano shared | Micro ~$10/mo; Small ~$15, Medium ~$60, Large ~$111, XL ~$210, 2XL ~$410; hourly, benchmark |

These quotas (except explicitly per project) aggregate across organization/projects, not per institute. Cost of staging or old project may consume allowances. Free plan appropriate for local/dev demo only; no production SLA assumptions, monitor inactivity pause and backups. Compute spend not covered by spend cap; cap overages may restrict service, never let a mock exam silently fail. Test cost thresholds and alert budgets.

Existing [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) prohibit using Pages as commercial SaaS/free business hosting; soft 100GB/mo bandwidth and site limits. Keep original learning app only if compliant. [Cloudflare Pages static pricing](https://developers.cloudflare.com/pages/functions/pricing/) requests for static assets free/unlimited; [limits](https://developers.cloudflare.com/pages/platform/limits/) Free 20k files, individual asset 25 MiB, build/custom-domain limits. Commercial app static shell on Cloudflare Pages/Workers static assets; dynamic requests/functions paid/limited separately. Do not serve private videos/large PDFs as static files. Custom domain, email, support, observability, tax may cost extra. Validate technical/commercial terms before purchase. A single commercial CDN shell can serve all institute paths; tenant-specific custom domains charge/limit later.

### Explicit assumptions (illustrative, not measurements)
- All listed students active monthly. Four ranked attempts × 100 questions / student / month. 20 batched saves plus start/submit per attempt ⇒ 88 Edge invocations/student (if every save wrapper; genuine usage includes resume, media, admin, jobs; measure actual). 400 answer rows per student/month; 12 months retained; rough 0.5 KB each including indexes => 2.4M / 24M / 240M rows, 1.2 / 12 / 120 GB, **excluding** extra tables, WAL, replicas, free space; model rather than assured disk. Add headroom for profiles, versions and events.
- Assume 25 MB nonvideo uncached egress/student/month incl safe payloads, PDF, auth/results; 5/30/200 GB nonvideo files stored respectively. Cached egress and Realtime costs excluded (no always-on sockets), actual PDF usage variable. Assume 100 / 500 / 5,000 simultaneous test participants for load testing, not implied by MAU.
- Hosting static $0 if free assets limits hold; paid domain/email/operational services outside table. Separate Micro staging $10/mo in paid org if running full month, before staging usage, plus potential backups/PITR/add-ons. One USD = ₹90 **illustrative planning rate, not current FX quote**; taxes/currency conversion extra.

| Scenario | 500 | 5,000 | 50,000 |
|---|---:|---:|---:|
| Attempts/month | 2,000 | 20,000 | 200,000 |
| Answer rows/month | 200,000 | 2M | 20M |
| 12mo answer-only disk | 1.2GB | 12GB | 120GB |
| Uncached egress | 12.5GB | 125GB | 1,250GB |
| Invocations (model) | 44k | 440k | 4.4M |
| Compute hypothesis | Micro–Small | Small–Medium | Large–2XL (or greater if peaks prove it) |
| Paid plan + compute minus credit | $25–30 | $30–75 | $126–425 |
| Disk modeled overage | $0 | $0.50 | $14 |
| Egress overage | $0 | $0 | $90 |
| File storage overage | $0 | $0 | ~$2.13 |
| Edge overage | $0 | $0 | ~$4.80 |
| Modeled core total, ex video | **$25–30** | **$30.50–75.50** | **$237–536** |
| Approx core INR | ₹2,250–2,700 | ₹2,745–6,795 | ₹21,330–48,240 |

Numbers are an illustrative baseline, NOT a guarantee; actual DB overhead/indexes, peak exam load, additional API/auth, file use and retention can increase dramatically. Include 20–30% contingency and monitoring. At 50k MAU no auth overage in Pro under modeled quota, but simultaneous events are primary bottleneck; rate-limited batched saves, expiry worker and finalization load must be measured. A full 5k parallel exam with 20 saves over an hour averages ~28 saves/sec but bursts much larger; if every student answers interactively, use coalescing and jitter, not a synchronized timer. Simulate 2× peak with failure injection before upgrading. RLS/TLS/transactions are non-negotiable; no actual DB usage metrics available.

### Video sensitivity (additional to core)

Assume 2 hours/month protected viewing per active student; libraries 100/500/2,500 hours. Delivered 60k/600k/6M minutes; stored 6k/30k/150k minutes. Cloudflare charges $5/1,000 stored + $1/1,000 delivered giving $30+60=$90; $150+600=$750; $750+6,000=$6,750. Actual delivery includes segment preloading; no guaranteed viewer count.
Bunny comparison assume 1.2 Mbps average bitrate (~0.54GB/hour), encoded stored size 2GB/hr for multiple renditions (measure actual), single storage region $0.01/GB, standard Asia $0.03/GB (volume $0.005/GB first 500 TB, test latency/terms). Delivery 540/5,400/54,000 GB, storage 200/1,000/5,000 GB. No DRM or transcription.

| Monthly additional video | 500 | 5,000 | 50,000 |
|---|---:|---:|---:|
| Bunny Standard Asia | ~$18.20 | ~$172 | ~$1,670 |
| Bunny Volume alternative | ~$4.70 | ~$37 | ~$320 |
| Cloudflare Stream | $90 | $750 | $6,750 |
| Core + Bunny Standard (modeled) | $43–48 | $203–248 | $1,907–2,206 |
| Core + Cloudflare Stream | $115–120 | $781–826 | $6,987–7,286 |

At 10h/student vs 2h, multiply **delivery component** by 5, not stored library. Bunny lower estimate depends on encoded storage and bitrate/region, not equivalent assurance; optional DRM adds fee + per license, live meeting seat cost separate, provider taxes and exams event peaks may change choice. No direct charge for compliant free public YouTube links, but cannot promise paid security. Charge institute enough to cover video/storage/operational overhead and transaction fees; avoid ₹0 promises for a commercial video-class provider. Check [Bunny pricing](https://bunny.net/docs/stream/pricing), [Cloudflare pricing](https://developers.cloudflare.com/stream/pricing/) at decision time.

## 7. Observability and release guardrails
- SLO proposals: p95 authorized save ack <1s under agreed peak, p95 start/submit command <2s excluding queued scoring with explicit pending status, final result p95 <30s after exam closes, zero lost acknowledged answers, zero duplicate finalized attempts, zero leak/key exposure. Measure in staging, revise achievable thresholds with stakeholder. Dashboards: connection pool/DB CPU, query p95, queue depth/expiry lag, failed/retry count, cache errors, provider bandwidth, spend vs budget.
- Crash/error monitoring redacts auth/answers/PII. CI typecheck/build, unit scorer, integration RLS/DB migrations, browser student and teacher/account switch flows, accessibility, dependency/secret scan, restore drill. Branch preview on separate dev database with synthetic data, no prod credentials. Deploy immutable versions, feature flags for ranked tests/payments, rollback code while retaining migration compatibility; no main or existing site modification now.
