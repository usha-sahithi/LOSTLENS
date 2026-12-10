# Project memory

## Product intent & audience

- **LOSTLENS**: lost-and-found web app where users report lost/found items, an explainable matching engine proposes matches, and ownership is verified before recovery.
- Tagline: "See the match. Find what's lost."
- Audience: general public (claimants, finders) plus moderators/admins; hackathon deliverable requiring public GitHub repo and Google Cloud Run deployment.
- Core user journey: report → match detection → verification (private Q&A challenge) → human approval → recovery coordination → recovered.
- Five-agent backend workflow (analysis, comparison, matching, verification, recovery) must execute real backend operations, not decorative UI cards; statuses/timestamps/errors persisted to AgentLogs.

## Brand personality & voice

- Professional, trustworthy, transparent — honest about system state (e.g., matches labelled "rule-based" when no Gemini key is configured; no fake success claims).
- Helpful and reassuring tone for users in the stressful situation of lost belongings; private data handled discreetly.

## Visual design & UX direction

- Light-blue theme; beautiful, non-cookie-cutter, production-worthy (per `.bolt/prompt`).
- Smooth animations with real interactions: animated hero (scanning/matching illustration), animated score rings on match cards.
- Recovery timeline: horizontal on desktop, vertical on mobile; shows timestamps and next required action.
- Responsive across desktop/tablet/mobile: collapsible sidebar, stacked cards, touch-friendly controls, no horizontal overflow.
- Item cards: photo, name, category, general location, date, Lost/Found label, View Details — never private identifying info.
- Forms accessible with full validation and clear error states; unconfigured services show setup requirements instead of fake data.

## Decisions, constraints & rationale

- Stack: Vite + React + TypeScript + Tailwind + lucide-react + `@/` path alias (per `.bolt/prompt`).
- **Supabase Postgres** (via provided connection) replaces a separate Express backend so the app can run/preview in this environment; server logic implemented as Supabase Edge Functions (e.g., `agents-run`).
- Schema: users, items, matches, verifications, notifications, recoveries, agent_logs — all with row-level security; matching weights category 35 / colour 30 / brand 20 / location-date 15 (approx.), with score breakdowns and explanations stored.
- Auth: real Supabase auth with protected dashboard routes; role-based access (claimant/finder/admin) enforced server-side; three demo accounts (password `lostlens-demo1`).
- Demo data clearly labelled: blue backpack pair, black wallet pair, white earbuds pair (user spec said "wireless"), one live 86% demo match.
- Security requirements: never expose private characteristics, verification answers, or credentials; rate limiting, server-side validation, safe image uploads (Supabase Storage bucket).
- Dockerfile, `.dockerignore`, README, Cloud Run docs were deliberately deferred (stage cancelled to keep app runnable).
- Preserve completed functionality when building later stages; never silently swap real integrations for fake data; don't claim tests/deployments passed unless actually verified.

## Open questions & assumptions

- Cloud Run as single Docker service will need external Postgres/object storage; Supabase can serve both, but deployment is untested — must not claim complete until tested.
- Gemini integration: image analysis works when a key is configured; otherwise rule-based fallback — confirm expected behaviour for judging/demo.
- Outstanding work: Docker/Cloud Run/README stage; end-to-end click-through of full demo workflow (including keys pair matching); minor polish (page-code cleanup, chunk-size warning, wiring sidebar "Potential Matches" into the verification page).
- GitHub repo requirements (public, one branch, <10 MB, .env.example, README, URL ending `.git`) not yet set up.
- Spec asked for wireless earbuds demo pair; implementation used white earbuds — verify acceptable.