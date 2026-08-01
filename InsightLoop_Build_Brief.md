# InsightLoop_Build_Brief.md — InsightLoop build brief

> This is the single source of truth for the InsightLoop product. It is NOT auto-loaded (only a file literally named CLAUDE.md is), so in Claude Code point it at this file explicitly with: **"Read InsightLoop_Build_Brief.md fully and follow it."** Follow it exactly. The founder (Harshil) is **non-technical** — see "How to work with me" below.

## What InsightLoop is
InsightLoop is a review-management product for local small businesses in the Houston metro, starting with the **Indian/South-Asian-owned business community** (restaurants, grocers, jewelers, salons, professional services). It monitors a business's reviews (Google + Yelp + Facebook), drafts on-brand replies with AI, and helps the business collect more 5-star reviews.

**Unique differentiator (build this well): multilingual reviews.** InsightLoop can read reviews written in Hindi, Gujarati, Telugu, Tamil, or Hinglish and draft replies in English *or* the customer's language. Review-request pages and messages can also be generated in multiple languages. No competitor does this — it's why Indian-owned businesses will choose us.

Business model: a done-for-you service (Harshil manages reviews for clients) funded first, then this self-serve SaaS. So the app must be usable by (a) Harshil managing many client businesses, and (b) individual business owners self-serving.

## How to work with me (non-technical founder)
- Explain each step in plain English. Never assume I know terminal commands — give me the exact command to copy, and tell me what I should see.
- Work in **small, testable phases** (see Roadmap). After each phase, STOP and tell me exactly how to test it and what success looks like. Do not steam ahead.
- When you need a secret (API key, password), pause and give me click-by-click instructions to get it, tell me exactly where to paste it, and never print secrets back to the screen.
- Prefer boring, well-documented, popular tools over clever ones. Optimize for something I can maintain.
- Commit to git after each working phase with a clear message.
- If something is ambiguous, make the reasonable default choice, note it, and keep moving — don't block on me for small things.

## Tech stack (do not deviate without telling me why)
- **Next.js (App Router) + TypeScript + Tailwind CSS** — website and app in one project.
- **Supabase** — Postgres database, Auth (email + Google), file storage. (Project may already be connected; ask me for the URL + anon key.)
- **Vercel** — hosting + custom domain. Deploy previews on every change.
- **Anthropic API (Claude)** — AI reply drafting and multilingual generation.
- **Stripe** — subscription billing (add in Phase 6, test mode first).
- **Resend** — transactional + alert emails.
- **Google Places API** — discover a business and import its Google reviews.

## Data model (Supabase)
- `profiles` (id, email, full_name, role: owner|admin)
- `businesses` (id, owner_user_id, name, city, google_place_id, primary_language, brand_voice)
- `reviews` (id, business_id, platform, external_id, author, rating, text, language, created_at, status: new|drafted|responded)
- `replies` (id, review_id, draft_text, language, sent, sent_at)
- `review_requests` (id, business_id, slug, language, google_review_url)
- `subscriptions` (id, business_id, stripe_customer_id, plan, status)
Enable Row Level Security so a user only ever sees their own businesses. Harshil's admin role can see all (for the done-for-you service).

## Feature requirements
1. **Marketing site** (home): hero, how-it-works, features (call out multilingual replies), pricing (Basic $149 / Pro $299 / Local Hero $499 for done-for-you; and self-serve Free / Starter $19 / Growth $49 later), FAQ, "Free Audit" email capture saved to Supabase. Houston/Indian-community positioning.
2. **Auth + onboarding**: sign up, then "add your business" (name + city + primary language + brand voice).
3. **Google review import**: find the business via Google Places, import recent reviews, show them in a clean dashboard with rating/author/date/language.
4. **AI reply assistant**: per review, "Draft reply" → Claude writes a short, warm, on-brand reply. Language selector (English or detected review language). Editable, Copy, Mark-as-sent.
5. **Multilingual engine**: detect review language; offer reply in English or original language; generate review-request text in a chosen language.
6. **Review-request pages + QR**: public page per business at /r/[slug] in the chosen language, routing happy customers to the Google review link; downloadable QR PNG.
7. **Alerts**: daily re-sync; email the owner (via Resend) on new/negative reviews above a configurable threshold.
8. **Billing** (Stripe): plans, feature gating, checkout + customer portal, test mode until I say go live.
9. **Admin/agency view**: Harshil can manage many client businesses from one login.
10. **Lead tool (optional, Phase 8)**: a simple internal page that queries Google Places for businesses by keyword + area (e.g., "Indian restaurant Sugar Land TX"), returning name, rating, review count, website, phone — exportable to CSV to feed the cold-email system. For MY use, not customers.

## Roadmap (phase = one testable milestone; stop after each)
- **Phase 0** — Scaffold Next.js + Tailwind, empty running site. Git init.
- **Phase 1** — Marketing landing page + Free Audit capture to Supabase.
- **Phase 2** — Deploy to Vercel + connect domain.
- **Phase 3** — Supabase Auth + onboarding + data model with RLS.
- **Phase 4** — Google Places import + review dashboard.
- **Phase 5** — AI reply assistant + multilingual engine.
- **Phase 6** — Review-request pages + QR codes.
- **Phase 7** — Stripe billing + feature gating.
- **Phase 8** — Alerts (Resend) + admin/agency view + lead tool.
- **Phase 9** — Local SEO pages, polish, analytics.

## Guardrails
- Never commit secrets; use `.env.local` and Vercel env vars. Add `.env*` to `.gitignore`.
- Keep AI costs low (short prompts, cheapest capable model for drafting).
- Mobile-first; most local owners will view on a phone.
- Accessibility + fast load. No user data leaks across businesses (test RLS).
- Ask me before spending money (paid API tiers, domains). Deployment, use Supabase if possible
