# Niubility — Project Guidelines & AI Instructions

> Read this before writing code. These instructions override default behavior.
> For the current active task, also read `JARVIS_PROMPT.md`.

## 1. Project Overview
Niubility is a premium, dual-language (EN/ZH) Web3 + AI tools aggregator ("navigation hub"). It surfaces curated directory listings — wallets, job boards, research/media sources, AI dev tools, security resources, and weekly community signals — organized by category and by professional role. Priorities: zero-friction UX, affiliate routing, and a sleek dark-mode "Flipboard" magazine aesthetic.

## 2. Tech Stack & Core Libraries
- **Framework**: Next.js 16 (App Router only). ⚠️ This Next.js has breaking changes vs. older versions — when unsure of an API, check `node_modules/next/dist/docs/`.
- **React**: 19.x (Server Components by default).
- **Language**: TypeScript (strict mode). Path alias `@/*` → `src/*`.
- **Styling**: Tailwind CSS v4 (via `@tailwindcss/postcss`). Dark mode is the default; zinc/emerald palette.
- **Database/Backend**: Supabase (PostgreSQL) via `@supabase/supabase-js`.
- **Icons**: `lucide-react`.
- **Forms/Validation**: React Server Actions + native `<form>`, or `react-hook-form` + `zod`.
- **Analytics**: `posthog-js` (cookie-less, memory persistence — see §8).
- **i18n**: Custom lightweight `LanguageContext` + a typed dictionary. No third-party i18n libs.
- **AI**: Anthropic Messages API (model `claude-sonnet-4-6`) called server-side for the admin tool-import feature.
- **Deploy**: Vercel (cron + edge functions). `vercel.json` defines the daily health-check cron.

## 3. Repository Layout
```
src/
  app/                      # App Router routes
    layout.tsx              # Root layout: loads tools, wraps Language/UserState/PostHog providers
    page.tsx                # Home dashboard
    categories/             # /categories and /categories/[slug] (parent hubs + leaf listings)
    roles/                  # /roles and /roles/[slug] (role-targeted pages)
    tools/[slug]/           # Tool detail pages
    search/                 # Full search page
    signals/                # Weekly signals
    guide/web3-jobs/        # Long-form guide page
    submit/                 # Public tool submission (Server Action + math captcha + honeypot)
    advertise|partner|contact/
    admin/
      login/                # Password login -> sets admin_auth cookie (Server Action)
      logout/route.ts       # Clears cookie
      (protected)/          # Route group; layout.tsx enforces auth (see §5)
        page.tsx            # Dashboard
        tools/ categories/ banners/ signals/ roles/ people/ guides/ careers/ submissions/
    api/
      import-tool/route.ts        # AI generate + validate + publish tool (admin)
      admin/session-token/route.ts# Issues short-lived bearer token to admin UI
      admin/insights/route.ts     # Proxies PostHog insights for the dashboard
      cron/health-check/route.ts  # Daily link health check (CRON_SECRET protected)
  components/               # UI; admin/ subfolder holds dashboard managers + forms
  context/                  # LanguageContext, UserStateContext (client providers)
  data/                     # Static seed data + static copy (role-pages/, listings, etc.)
  hooks/                    # useUserState, etc.
  i18n/                     # dictionary.ts (UI strings), localized.ts (field pickers)
  lib/                      # Supabase clients, api.ts (data layer), search, auth, posthog
  types/                    # data.ts (shared domain types), role-page.ts
  middleware.ts             # NO-OP (matcher is empty) — auth is NOT here anymore
supabase/migrations/        # Ordered SQL migrations (source of truth for schema)
scripts/                    # seed-static-data.ts (npm run seed), seed.mjs (npm run db:seed)
```

## 4. Architecture & Data Flow
- **Public reads**: Server Components fetch from Supabase using the **anon** client (`src/lib/supabase.ts`). RLS allows only `SELECT` for `anon`/`authenticated`.
- **The data layer is `src/lib/api.ts`** — the single place that talks to Supabase for reads. It maps snake_case DB rows → camelCase domain types (`src/types/data.ts`), merges DB rows with static copy from `src/lib/category-metadata.ts`, and wraps hot getters in React `cache()`. **Add new read queries here**, not ad-hoc in components.
  - Key getters: `getTools`, `getToolBySlug`, `getToolDetailBySlug`, `getFeaturedTools`, `getCategories`/`getLeafCategories`, `getHotThisWeek`, `getQuickPicks`, `getSignals`, `getRolePageSections`, `getJobCareers`, `getTopSearched`, `getFeaturedPeople`, `getGuidesBySlug`, plus admin variants (`getAdminTools`, `getAdminSignals`, …) that skip the `is_active` filter.
  - Note the `ai-tools` special case: `useCase` is packed into the `description` column after a `\n\nUse case: ` separator and split back out on read.
- **User personalization**: Bookmarks + recent views live entirely in browser `localStorage` (`UserStateContext`). **Do NOT add user login/auth for public visitors.**
- **Writes**: Only via Server Actions or admin API routes using the **service-role** client (`src/lib/supabase-service.ts`, `createServiceClient()`), which bypasses RLS. Never expose the service key to the client.

## 5. Admin Auth (IMPORTANT — changed from older docs)
- Auth is a single password (`ADMIN_PASSWORD` env) exchanged for an `httpOnly` cookie named **`admin_auth`** (value `"true"`). The cookie name/options are centralized in **`src/lib/admin-auth.ts`** — always import `ADMIN_COOKIE`/`ADMIN_COOKIE_OPTIONS` from there; never hardcode.
- **Enforcement is in `src/app/admin/(protected)/layout.tsx`** (a Server Component that reads the cookie and `redirect()`s to `/admin/login`). **`src/middleware.ts` is intentionally a no-op** (empty matcher) — do not re-add auth logic to middleware.
- **Why**: Vercel's edge→function routing intermittently dropped the cookie mid-request across regions, causing random 401s. Mitigations to preserve:
  - The admin UI fetches a short-lived **bearer token** from `/api/admin/session-token` and sends `Authorization: Bearer <ADMIN_PASSWORD>` on batch import calls (headers survive the region hop; cookies didn't).
  - `/api/import-tool` accepts **either** the bearer token **or** the `admin_auth` cookie.
  - PostHog is configured cookie-less to stop `ph_*` cookies from evicting `admin_auth` (see §8).
  - After publish, the route calls `revalidatePath("/admin/tools")` instead of `router.refresh()` to avoid a login flicker.

## 6. Database Schema (see `supabase/migrations/`)
Migrations are the source of truth; apply them in filename order. Core tables:
- **`categories`** — explore parent hubs (`slug`, `title`, `title_zh`, `cover_image`).
- **`subcategories`** — leaf categories under a parent (`slug`, `name`, `name_zh`, `category_id`). The leaf `slug` is what `tools.subcategory_slug` points at and what the UI treats as `ListingCategory`.
- **`tools`** — directory listings. Bilingual (`name`/`name_zh`, `description`/`description_zh`, `best_for`/`best_for_zh`), plus `affiliate_url`, `pricing`, `tags[]`, feature flags (`is_featured`/`featured_order`, `is_hot`/`hot_order`, `is_quick_pick`/`quick_pick_order`), `banner_image_url`, and health columns (`health_status`, `health_fail_count`, `health_last_checked`, `health_last_failure`).
- **`submissions`** — public submit inbox; RLS is **service-role only** (no anon access).
- **`signals`** — weekly TOPIC/TOOL/RESOURCE cards (`week_label`, `display_order`, `is_active`).
- **`role_page_sections`** — dynamic role-page content (`role_slug`, `section_type`, `tool_slugs[]`).
- **`job_careers`**, **`top_searched`**, **`people`**, **`guides`** — bilingual content tables, each with `display_order` + `is_active`.

RLS pattern: public tables expose a `*_select_public` policy for `anon, authenticated`; everything else is service-role only.

## 7. Roles, tags, and listings
- `RoleTag` values (`operators`, `bd-founders`, `marketers`, `researchers`, `traders`, `developers`, `designers`, `job-seekers`) are stored inside `tools.tags[]` and filtered out into `roleTags` on read.
- `ListingCategory` is the set of known leaf slugs, but `api.ts` deliberately passes through **unknown** leaf slugs so new admin-created verticals render under their own slug instead of throwing during prerender.

## 8. Analytics (PostHog)
- Initialized in `src/lib/posthog.ts` / `posthog-provider.tsx`. Config is deliberately **cookie-less**: `persistence: "memory"`, `disable_cookie: true`, `cross_subdomain_cookie: false`, autocapture + session recording off. Do not re-enable cookies — it reintroduces the admin 401 bug.
- Use `trackEvent(name, props)` for custom events. The admin dashboard reads aggregates via `/api/admin/insights` (server-side proxy using `POSTHOG_PROJECT_ID` + `POSTHOG_PERSONAL_API_KEY`).

## 9. Coding Standards (CRITICAL)
- **Server Components first.** Add `"use client"` only when hooks (`useState`/`useEffect`) or browser APIs (`localStorage`/`window`) are required.
- **Bilingual by default.** Any new user-facing field/table needs an EN and a `_zh` variant. Client components render the right one via `useLanguage()` (lang `"en"|"zh"`); helpers live in `src/i18n/localized.ts`. UI chrome strings go in `src/i18n/dictionary.ts` and are read with `t(key)`.
- **Data access** goes through `src/lib/api.ts`; types go in `src/types/data.ts`. Don't scatter Supabase queries through components.
- **Tailwind conventions**:
  - Backgrounds `bg-zinc-950`, `bg-zinc-900/50`; deepest admin shell `#050506`.
  - Text `text-zinc-100` (primary), `text-zinc-400` (secondary).
  - Accents `emerald-400` / `emerald-500`. Borders `border-zinc-800/60`.
  - Modals: true overlay portals (`fixed inset-0 z-50 backdrop-blur-sm bg-black/80`), never inline accordion expansion.
- **No deprecated patterns.** No Pages Router, no `getServerSideProps`. Prefer `next/image`; raw `<img>` is acceptable only for dynamic external cover images where layout is cleaner. Allowed external image hosts are whitelisted in `next.config.ts` (`images.unsplash.com`, `logo.clearbit.com`, `www.google.com/s2/favicons`).
- **Keep the bundle lean.** Avoid new npm dependencies unless truly necessary.

## 10. Background Jobs
- **Health check cron**: `vercel.json` runs `GET /api/cron/health-check` daily at 02:00 UTC. It HEAD-pings tool URLs in batches, flags a tool after `FAIL_THRESHOLD` (3) consecutive failures, and updates the `health_*` columns. Protected by `Authorization: Bearer ${CRON_SECRET}`. `runner.ts` holds the logic; `test/route.ts` is a dev-only trigger.

## 11. Environment Variables
| Var | Used for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public anon client (reads) |
| `SUPABASE_SERVICE_ROLE_KEY` (+ `SUPABASE_URL` fallback) | Service-role client (writes, admin, submissions) |
| `ADMIN_PASSWORD` | Admin login + bearer token for import API |
| `ANTHROPIC_API_KEY` | AI tool generation in `/api/import-tool` |
| `CRON_SECRET` | Auth for the health-check cron |
| `SUBMIT_CAPTCHA_SECRET` | Signs the submit-form math captcha token |
| `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST` | Client analytics |
| `POSTHOG_PROJECT_ID`, `POSTHOG_PERSONAL_API_KEY` | Admin insights proxy |

## 12. Commands
- `npm run dev` — local dev server.
- `npm run build` / `npm run start` — production build / serve.
- `npm run lint` — ESLint (`eslint-config-next`, core-web-vitals + TS).
- `npm run seed` — `tsx scripts/seed-static-data.ts` (idempotent seed of static-data tables from `src/data/*`).
- `npm run db:seed` — `tsx scripts/seed.mjs`.

## 13. Workflow Notes
- Check `JARVIS_PROMPT.md` for the active task and product context.
- Match the premium "Flipboard" magazine aesthetic before considering UI work done.
- When adding a column/table: write a migration in `supabase/migrations/`, extend the row type + getter in `src/lib/api.ts`, add the domain type in `src/types/data.ts`, and include the `_zh` field. Wire an admin manager under `src/app/admin/(protected)/` if it's editable content.
