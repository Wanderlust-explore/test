# 01 · Current Study Hub: evidence-based inventory

## Scope and confidence

Source-reviewed at `f6b9e370e36daa89853c7a9ab77bb4b61c9709a1`. Existing docs: [README](../README.md), [maintained guides](../documents/README.md), [SQL catalogue](../supabase/migrations/README.md), [implementation report](../MASTER_IMPLEMENTATION_REPORT.md), [previous implementation plan](../IMPLEMENTATION_COMPLETE.md), [deployment guide](../DEPLOYMENT.md), security guide/alert headings, and module-specific guides. Past reports describe personal-study functionality; code and committed SQL outrank claims in documents. Earlier optional items e.g. password-reset UI, profile, email resend, idempotency, offline support need re-evaluation: offline now exists; idempotency and complete reset still are not evidenced.

**Verified:** actual repository tree, application routes and services, schema SQL and all ten migrations, clean prior setup, `npm run typecheck` and `npm run build` passed with placeholder Supabase configuration. Build main JS ~981 kB minified/246 kB gzip, PDF worker ~1.38 MB. This is not functional/browser or production testing. No live Study Hub Supabase project accessible; actual RLS, SQL grants, data, auth settings, storage, applied migrations, provider configuration and cloud behavior are unverified. No changes to code/schema/data.

## Stack and entry points

| Layer | Observed |
|---|---|
| App | React 18, TS, Vite 6, React Router 6, Tailwind 4, Lucide, Framer Motion; `package.json`, `src/main.tsx`, `src/App.tsx`. |
| Browser | BrowserRouter with basename, Vite relative base, PWA/service worker; static assets in `public/`. |
| UI | `src/index.css`, `useTheme.ts`, mobile layouts and existing design tokens, Dashboard + tabs. |
| Data | `@supabase/supabase-js`, `src/lib/supabase.ts`, `services/database.ts`, `services/srs.ts`; local storage fallback and pending sync. |
| Authoring | Markdown/text utilities, pdfjs-dist, mammoth, Konva whiteboard, drag/drop, recharts. |
| Deployment | `.github/workflows/deploy.yml` checks out branch, Node 20, npm ci, Vite build, Pages artifact/deploy on push to main/master/manual. No checked-in trusted app server, no Edge Functions directory, no automated application test command in package scripts (dev/build/typecheck). Baseline old app remains on its existing deployment. |

## User-visible modules

| Module / route | Actual implementation | Reuse boundary |
|---|---|---|
| Account | `hooks/useAuth.ts:57–139` signup, email confirmation handling, signInWithPassword, signout, reset email method. `AuthGate.tsx:31–109` optional sign-in dialog plus unconditional children. | UI patterns and Auth identity; no mandatory auth guard, approval, tenant membership, privileged role or complete password reset UI/recovery handler evidenced. |
| Dashboard, library, practice | `App.tsx:735–748`, `Dashboard.tsx`, `services/database.ts:113–191`; own + globally public papers, filters, guest/demo, practice generation, offline cache. | Library design, filters, personal practice; replace access queries and cache by tenant/entitlement. |
| Authoring studio | `App.tsx:750–764` route renders `AdminTestStudio` using effective user rather than server-established role. `AdminTestStudio.tsx:70,313–317` builder/preview/import/save private paper. | Good authoring UI; not an actual admin authorization boundary or publish workflow. |
| Import | `JsonImporter.tsx:59,191–199,243–245`, `utils/validator.ts:5–175,211–289`; single/batch JSON paper validation, duplicate checks, previews, export. | Parser/UI; no canonical question bank, controlled independent question imports, CSV/XLSX mapping or server validation. |
| Tests | `ExamInterface.tsx:18–127,221–294`; MCQ, timer based on local absolute deadline, palette/review markers, keyboard navigation, local autosave every 5s, resume and timer-triggered submit while page runs, correct/incorrect feedback in practice. `QuestionPalette.tsx` reusable UI. | Presentation only. No server exam start/expiry/auto-submit, no authoritative session, answer secrecy or rank. `PaperJSON.sections` exists (`types/index.ts:49`) but timed per-section constraints and server enforcement not evidenced. |
| Scores/results | `utils/grader.ts:3–55` client compares option index, adds marks, subtracts negative marks, floors total at 0. `ExamInterface.tsx:234–259` sends computed summaries and flags; `database.ts:456–517` local first, separate inserts and queue. `ResultsPage.tsx:216–217` subject/topic breakdown; dashboard charts. | Personal practice and display, not valid official grades. Concurrent finalization, rank, cohort comparison, versioned scoring, change audit absent. |
| Notes / books | `StudyNotes.tsx`, `StudyBooks.tsx`, `EReaderView.tsx`, `MarkdownViewer.tsx`; Markdown/text, personal notes, subject/book/chapters, ordering, HTML interactive chapters. `utils/studyDocumentImporter.ts:10–60` browser PDF/DOCX text extraction, 25 MiB / 500 page client guard, scanned PDF needs OCR. | Editors/readers useful; don't confuse notes-as-books with controlled learning courses, file storage, ebook licensing or assignment. |
| Rich study tools | `StudyWhiteboards.tsx`, `WhiteboardEditor.tsx`, `StudyPlanner.tsx`, `Flashcards.tsx`, `services/flashcards.ts` JSON note types and self-study plan/rating. | Personal practice companion; introduce safe structured content and per-user progress, isolate from institute records. |
| Review and analytics | `ReviewDashboard.tsx`, `ReviewSession.tsx`, `services/srs.ts:76–166,283–304`, `ResultsPage` and `utils/grader`. Mistakes, bookmarks, SM-2 review schedule; personal performance only. | Keep concept; redesign security, history retention and report queries. |
| Offline | `services/database.ts:7–31,113–191,418–517,712–726,780–879,887–945`, `public/sw.js`, `usePWA.ts`. | Static app and public practice work offline in principle; unsafe to reuse authenticated caches/queues unmodified. |

## Committed schema (eight tables, no institute ID)

See full access audit and proposed replacements in [03_DATABASE](03_DATABASE.md).
- `profiles`: auth.users UUID, display_name/avatar/created. Signup trigger copies profile attributes, not role.
- `papers`: owner TEXT, paper metadata, subjects, whole `raw_json`, global public/private flag; demo.
- `attempts`: owner, paper FK (cascade), client-generated score/timing/counts/completion.
- `attempt_questions`: attempt FK (cascade), selected answer, correctness, question ID/index, time, flags.
- `bookmarks`: owner, plain paper/question IDs, category, unique owner/paper/question.
- `mistakes`: owner, free-text paper/question refs, answers/options/solution, resolution/SRS fields, no FK to paper.
- `reviews`: owner, mistake FK/cascade, quality, interval/ease, response time, correctness.
- `notes`: owner, content text, self-FK/cascade, file type enum-like CHECK (`md,txt,html,book,whiteboard,study_plan,flashcard`), ordering, subject/topic, study-level/curriculum/files and pin metadata.

All 10 migrations read; they add visibility, notes, book hierarchy, subject default, study metadata, allowed file types (whiteboard/plan/cards), review functions, retention. They are named feature scripts rather than a timestamped ledger, several repeat constraints; baseline schema snapshot and incremental migrations may not agree on live history. Do not run them blindly.

## Source-observed risks, not live-confirmed exploits

| Priority | Evidence | Why it matters / acceptance |
|---|---|---|
| P0 | `types/index.ts:10–33,73`; `database.ts:113–191,732–734,763–778`; `schema.sql:23–38,174–188`. Full raw_json incl answer & solution read, cached and exportable. | Ranked exam answers must not be in network payload, browser JS storage, client type or public export before authorized release. Already-public papers cannot be considered secret; use new vetted item versions. |
| P0 | `schema.sql:50–88,190–209`; `ExamInterface.tsx:234–259`; `database.ts:456–517`. Client controls score and response correctness. | Server-only finalization, no client INSERT/UPDATE score fields, transaction + versioned keys. |
| P0 | `database.ts:7–18,113–191,418–451,780–879,887–945,1150–1195`. Global localStorage data merged or relabelled to new logged-in user; single session key; guest fallback. | New origin/cache namespace per environment+user+tenant, explicit guest import only, immutable queue owner checked, deny privileged offline content. Test logout/relogin and local stale data with two synthetic accounts. |
| P0 | `public/sw.js:77–101` routes Supabase GET through network-first cache path. | Inspect network-first cache behavior; bypass authenticated and protected responses entirely, no cross-account/offline stale access. |
| P0 | `schema.sql:167–172,275–279`: reviews policy exists but full baseline omits enabling RLS for reviews; migration `add_spaced_repetition.sql:39` enables it. Three review RPCs are SECURITY DEFINER with no explicit caller ownership checks in shown SQL. | Actual grants/owner/runtime not accessible. New schema default deny, test anon and each role, audit current deployment privately before any transfer. |
| P1 | `schema.sql:329–342` and migration update a mistakes.updated_at column absent from baseline table; stats aggregate expression needs controlled test. | No confirmed runtime failure; test migration and review RPC in disposable database, maintain clean install/upgrade parity. |
| P1 | `schema.sql:234–270` profile trigger catches exceptions; `AuthGate.tsx` login/signup only; `useAuth.ts:126–139` reset method unused. | Verify profile creation transaction, invite/approval, complete reset flow, avoid role from metadata. |
| P1 | `schema.sql:434–455` scheduled 7-day mistake purge incl review cascade; local prune. | Institute analytics and student record retention must be separately specified, not inherited from personal notes. |
| P1 | `StudyBooks.tsx:477–484` iframe with scripts/forms allowed; no same-origin flag. | Preserve isolation and add restrictive CSP/sanitization/approval, separate origin or safe content types, disallow arbitrary instructor JS/network requests by default. |
| P1 | `schema.sql:466` parent FK only id; paper and attempts owner text not auth FKs; reviews FK lacks same owner scope. | Composite tenant FK, prohibit cross-tenant linkage. Cascade deletes must not erase academic records. |
| P1 | Git tracked root .env filename, prior security docs mention earlier concern. | Review privately; do not infer secrets actually present, no values accessed. |

## Explicitly missing/unknown

No institute/batch/enrollment/roles database, no server-scored test or canonical question bank, no course section/lesson/progress/certificate model, no products/entitlements/payment or billing ledger, no protected media storage policies, live class integration, server notification service, institute aggregate reporting or audit table identified. Existing code is not proof of production behavior. Need authorized read-only live schema export and migration ledger, auth settings, storage policy list, provider deployment details and anonymized counts before implementation or migration. No need to export real student content or secrets for this review.
