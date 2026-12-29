# UX Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build Vera Tornes' client-facing UX portfolio: a public site (Home, Work, Project, Services, About, Contact) plus an admin where Vera edits all content without code.

**Architecture:** A monorepo with two apps. `backend/` is a Codehooks.io (free plan) app. It owns the data (projects, services, site content, messages, admin credential), serves a JSON API, sends email via Resend, and signs Cloudinary uploads. `web/` is a React + Vite SPA on Cloudflare Pages. It loads all public content in **one bundled request per visit** and serves images from Cloudinary. The backend's business logic lives in pure modules behind a small `Store` interface so it can be unit-tested with an in-memory fake. Route files stay thin.

**Tech Stack:** Codehooks (`codehooks-js`, `coho` CLI), Node 20+, Vitest; React 18, Vite, TypeScript, React Router, Tailwind CSS, shadcn/ui, @testing-library/react; Resend (HTTP API); Cloudinary (signed direct upload); Cloudflare Pages.

**Spec:** `docs/superpowers/specs/2026-12-29-portfolio-design.md`. Read it fully before Task 1. It also points to the reference mockups in `.superpowers/brainstorm/*/content/` (`home-pearl.html` option A, `work-carousel.html`, `about-card.html`).

## Global Constraints

- English only; no language switcher.
- **Never feel messy.** Tidy grid, generous spacing, **max 3 post-its per page**, color only on post-its and the highlighter.
- **Exactly three fonts**, loaded from Google Fonts: **Inter** (all readable text, the wordmark, the admin), **Courier Prime** (corner meta labels, page numbers, field labels, the About ID card), **Caveat** (post-its, margin notes, the signature). No other font families anywhere.
- Colors (Tailwind tokens): `pearl #efebe3`, `ink #232323`, `muted #6b665e`, `line #d8d2c6`, `rose #b07a7c`, `pink #e3b9bd`, `slate #8a9fb0`, `sky #cfe0ea`, `butter #ecdcaa`, `olive #ad9f62`, `peri #6f6f9a`, `lav #c3c0e3`.
- shadcn/ui is re-themed to these tokens and must never look like default shadcn on the public site.
- Project types are exactly `client | school | personal`, with labels "Client work", "School project", "Personal project". School and personal projects are always visibly labeled. Work order is client first, then school, then personal, then by `order`.
- Notifications go to `vera@tinkertank.no`. The admin login email is `vera@tinkertank.no`.
- Free plans only. The public site must make **≤ 1 Codehooks request per page load** (the bundle, cached in `sessionStorage`), and images never load from Codehooks.
- No analytics and no cookies. Store the admin session token in `localStorage`, not a cookie.
- Respect `prefers-reduced-motion` everywhere. Animations are transform/opacity only.
- Responsive down to 360px wide, with no horizontal scroll.
- Default copy: promise "A clear plan up front, weekly updates, no surprises on scope or price." Services: "User insight": "Find out what your users actually need, and why they get stuck."; "UI design": "A product that looks trustworthy and is easy to use."; "UX improvement": "Fix what's costing you customers."
- Contact thanks text: `Thanks, I'll get back to you within {replyDays} days.`
- **Git:** the folder isn't a repo yet; Task 1 initializes it. Get Vera's go-ahead before the first commit. Add `.superpowers/`, `node_modules/` and `.env*` to `.gitignore`.

## Review Focus

1. **The API is rate-limited or down when a client opens the site.** Pages should show a calm "Having a moment, try again in a minute" state with the contact email, never a blank page or a crash. Tested in Task 6 (`api.test.ts`) and Task 7 (`Home.test.tsx`).
2. **A sparse project** (no images, no results, no quote, no before/after). The project page should hide empty sections, with no empty headings or "undefined". Tested in Task 9.
3. **Email sending fails** (Resend down or missing key). The message should still be saved with `emailSent: false`, and the client should still see the thanks text. Tested in Task 4.
4. **Zero or one published project.** The Work carousel should render without errors (empty state or a single centred card) and keyboard handling shouldn't throw. Tested in Task 8.
5. **The admin session expires mid-edit.** A 401 on save should keep the form values, open a re-login dialog and retry the save after login. Tested in Task 11.

---

## File Structure

```
portfolio/
  .gitignore
  README.md                         # builder notes: setup, deploy, env vars
  docs/vera-guide.md                # plain-language guide for Vera (Task 13)
  backend/
    package.json  config.json(coho) vitest.config.js
    index.js                        # route wiring only
    lib/
      store.js                      # createStore(conn) -> Store  (Codehooks adapter)
      memoryStore.js                # createMemoryStore() -> Store (tests)
      schemas.js                    # validate*/normalize* for every entity
      auth.js                       # hashing, sessions, reset tokens
      content.js                    # public bundle + admin CRUD + reorder
      contact.js                    # submitMessage, message admin ops
      email.js                      # sendEmail via Resend
      uploads.js                    # Cloudinary signature
      backup.js                     # exportAll
      http.js                       # cors, json helpers, requireAdmin middleware
    test/*.test.js
  web/
    package.json vite.config.ts tailwind.config.ts components.json index.html
    public/_redirects               # SPA fallback for Cloudflare Pages
    src/
      main.tsx  App.tsx (routes)
      styles/globals.css            # tokens, fonts, shadcn theme vars
      lib/api.ts                    # public bundle + admin client
      lib/types.ts                  # shared TS types (mirror backend schemas)
      lib/projects.ts               # sortProjects, typeLabel, sectionLabels
      components/site/              # Layout, MetaBar, PillNav, PostIt, Highlight, BeforeAfter, ErrorState, Carousel, IdCard
      components/ui/                # shadcn generated
      pages/                        # Home, Work, Project, Services, About, Contact, NotFound
      admin/                        # AdminLayout, Login, Forgot, Reset, Projects, ProjectEdit, Services, ServiceEdit, SiteContent, Messages, Settings, useAdminApi.ts, ImageField.tsx
    src/**/*.test.tsx
```

## Data Model (shared, mirrored in `web/src/lib/types.ts`)

```ts
type Image = { url: string; publicId: string; alt: string; width?: number; height?: number }
type ProjectType = 'client' | 'school' | 'personal'
type Project = {
  _id: string; slug: string; title: string; resultLine: string; type: ProjectType
  context: { client?: string; industry?: string; role?: string; timeframe?: string; course?: string; assignment?: string; team?: string }
  problem: string
  steps: { text: string; images: Image[] }[]
  beforeAfter: { before: Image; after: Image; caption: string }[]
  results: { value: string; label: string }[]      // max 3
  plainWins: string[]
  quote: { text: string; attribution: string } | null
  postIt: string | null
  serviceIds: string[]; cover: Image | null
  published: boolean; featured: boolean; order: number
}
type Service = { _id: string; title: string; description: string; whatYouGet: string[]; marginNote: string | null; order: number }
type Site = {
  heroHeadline: string; heroHighlight: string /* substring of headline to highlight */; heroSubline: string; heroNote: string | null
  promise: string; whyUx: string; replyDays: number
  about: { photo: Image | null; blurb: string; basedIn: string; howIWork: string[]; funFact: string | null }
}
type Message = { _id: string; name: string; email: string; company: string; serviceId: string /* or 'unsure' */; message: string; createdAt: string; handled: boolean; emailSent: boolean }
type PublicBundle = { site: Site; services: Service[]; projects: Project[] }   // published only, sorted
```

Collections: `projects`, `services`, `site` (single doc `_id: 'main'`), `messages`, `admin` (single doc `_id: 'admin'`: `{email, passwordHash, salt, iterations}`), `sessions` (`{_id: sha256(token), expiresAt}`), `resets` (`{_id: sha256(token), expiresAt}`). The key-value store holds rate-limit counters.

## API (all JSON, base `/api`; admin routes need `Authorization: Bearer <token>`)

| Method & path | Body → Response |
|---|---|
| `GET /public/bundle` | → `PublicBundle`, `Cache-Control: public, max-age=300, stale-while-revalidate=86400` |
| `POST /contact` | `{name,email,company?,serviceId,message,website}` (`website` = honeypot) → `201 {ok:true}`; `400 {error, fields}`; `429` |
| `POST /setup` | `{email,password}` → `201` only if no admin exists; else `409` |
| `POST /auth/login` | `{email,password}` → `{token, expiresAt}`; `401` |
| `POST /auth/logout` | → `204` |
| `POST /auth/forgot` | `{email}` → always `204` |
| `POST /auth/reset` | `{token,password}` → `204`; `400` |
| `POST /auth/password` | `{current,next}` → `204`; `401` |
| `GET/POST /admin/projects`, `PUT/DELETE /admin/projects/:id`, `POST /admin/projects/reorder {ids}` | full `Project` (without `_id` on create) |
| same shape for `/admin/services` | |
| `GET/PUT /admin/site` | `Site` |
| `GET /admin/messages`, `PATCH /admin/messages/:id {handled}`, `DELETE /admin/messages/:id` | |
| `POST /admin/uploads/sign` | `{folder}` → `{cloudName, apiKey, timestamp, signature, folder}` |
| `GET /admin/backup` | → `{exportedAt, site, services, projects, messages, images: Image[]}` as an attachment |

Env vars (set once by the builder with `coho set-env --encrypted`): `RESEND_API_KEY`, `NOTIFY_EMAIL=vera@tinkertank.no`, `MAIL_FROM` (default `Portfolio <onboarding@resend.dev>`), `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `SITE_ORIGIN` (comma-separated allowed CORS origins), `RESET_URL_BASE` (e.g. `https://<site>/admin/reset`).

---

### Task 1: Repo, backend scaffold, Store interface, schemas

**Files:**
- Create: `.gitignore`, `README.md`, `backend/package.json`, `backend/vitest.config.js`, `backend/index.js` (a `GET /api/health` returning `{ok:true}`), `backend/lib/store.js`, `backend/lib/memoryStore.js`, `backend/lib/schemas.js`
- Test: `backend/test/schemas.test.js`, `backend/test/memoryStore.test.js`

**Interfaces:**
- Produces: `Store` = `{ list(col, filter?) → Promise<doc[]>, get(col, id) → Promise<doc|null>, insert(col, doc) → Promise<doc>, update(col, id, patch) → Promise<doc|null>, replace(col, id, doc) → Promise<doc>, remove(col, id) → Promise<boolean>, incr(key, ttlMs) → Promise<number> }`. `insert` assigns `_id` if missing. `createStore(conn)` adapts the Codehooks `Datastore.open()` connection (`insertOne/getOne/getMany().toArray()/updateOne/replaceOne/removeOne`, `incr(key, 1, {ttl})`). Check the exact method names against the current codehooks-js docs.
- Produces: in `schemas.js`, `validateProject(input) → {ok:true, value:Project-without-_id} | {ok:false, fields:{[path]:message}}`, plus `validateService`, `validateSite`, `validateMessageInput`, `slugify(title) → string`, `defaultSite() → Site`, `defaultServices() → Service[]` (the three services from Global Constraints, order 0–2).

- [ ] **Step 1:** Run `git init` (after Vera's OK), create `.gitignore`, then `cd backend && npm init -y && npm i codehooks-js && npm i -D vitest`. Set `"type":"module"` and `"test":"vitest run"`.
- [ ] **Step 2: Write failing tests**

```js
// schemas.test.js
test('rejects unknown project type', () => {
  expect(validateProject({ ...minimalProject, type: 'hobby' }).fields.type).toBeTruthy()
})
test('fills optional fields with empty defaults', () => {
  const r = validateProject({ title: 'A', resultLine: 'B', type: 'school' })
  expect(r.ok).toBe(true)
  expect(r.value).toMatchObject({ steps: [], beforeAfter: [], results: [], plainWins: [], quote: null, postIt: null, serviceIds: [], cover: null, published: false, featured: false, slug: 'a' })
})
test('caps results at 3', () => { expect(validateProject({ ...minimalProject, results: Array(4).fill({ value: '1', label: 'x' }) }).fields.results).toBeTruthy() })
test('message requires valid email and non-empty message ≤ 5000 chars', ...)
test('site replyDays must be integer 1–30', ...)
test('heroHighlight must be a substring of heroHeadline or empty', ...)
test('slugify("Checkout, rebuilt!") === "checkout-rebuilt"', ...)
// memoryStore.test.js: insert assigns _id; update merges; remove returns false for missing; incr counts and resets after ttl (fake timers)
```

- [ ] **Step 3:** Run `npx vitest run`. Expected: FAIL (modules missing).
- [ ] **Step 4:** Implement `schemas.js`, `memoryStore.js` and `store.js`. Write `index.js` with `app.get('/api/health')`, and override Codehooks' default API-key auth for public routes with `app.auth('/api/*', (req,res,next)=>next())`, since our own middleware guards admin routes. `export default app.init()`.
- [ ] **Step 5:** Run `npx vitest run`. Expected: PASS. Run `coho deploy`, then `curl https://<project>.api.codehooks.io/dev/api/health`. Expected: `{"ok":true}`.
- [ ] **Step 6:** Commit `feat(backend): scaffold, store interface, schemas`.

### Task 2: Auth (setup, login, sessions, password change, reset)

**Files:**
- Create: `backend/lib/auth.js`, `backend/lib/http.js`
- Modify: `backend/index.js` (wire the `/setup` and `/auth/*` routes)
- Test: `backend/test/auth.test.js`

**Interfaces:**
- Consumes: `Store` (Task 1).
- Produces in `auth.js` (all take `store` first; `now` injectable for tests):
  `hashPassword(pw) → {passwordHash, salt, iterations}` (PBKDF2-SHA256 via `crypto.subtle`, 210000 iterations, 16-byte salt, hex); `verifyPassword(pw, rec) → boolean` (constant-time compare);
  `setupAdmin(store, {email,password}) → {ok}|{error:'exists'}`; `login(store, {email,password}, now) → {token, expiresAt}|null` (32 random bytes hex, stored as sha256, TTL 14 days);
  `authenticate(store, token, now) → boolean`; `logout(store, token)`;
  `changePassword(store, {current,next}) → boolean`; `createReset(store, email, now) → token|null` (TTL 1 hour, only for the admin email); `consumeReset(store, {token,password}, now) → boolean` (single use; also deletes all sessions).
  Minimum password length: 10.
- Produces in `http.js`: `requireAdmin(store)` middleware (401 `{error:'unauthorized'}`), `cors(origins)` middleware (handles `OPTIONS`, allows `Authorization, Content-Type`), `json(res, status, body)`.

- [ ] **Step 1: Write failing tests:** setup works once, then returns `exists`; login fails with the wrong password and for the wrong email; a token works until 14 days, then `authenticate` is false (inject `now`); logout invalidates; changePassword with the wrong current returns false and the old password still works; a reset token works once, expires after 1h, is null for an unknown email, and consuming it logs out existing sessions; a password shorter than 10 is rejected everywhere.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement `auth.js` and `http.js`, and wire the routes. `/auth/forgot` calls `createReset`, and when a token is returned it calls `sendEmail` (Task 4) with the link `${RESET_URL_BASE}?token=…`. Until Task 4 lands, stub the email via an injected `send` function. Always respond `204`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(backend): admin auth with sessions and password reset`.

### Task 3: Content API (public bundle + admin CRUD)

**Files:**
- Create: `backend/lib/content.js`
- Modify: `backend/index.js`
- Test: `backend/test/content.test.js`

**Interfaces:**
- Consumes: `Store`, `validate*`, `defaultSite`, `defaultServices`, `requireAdmin`.
- Produces: `getBundle(store) → PublicBundle`. It returns only published projects, sorted with `sortProjects`, and services by `order`. If the `site` doc is missing it returns `defaultSite()`, and if no services exist, `defaultServices()`. It strips `serviceIds` that point to deleted services. `sortProjects(projects)`: by type rank `client 0, school 1, personal 2`, then `order`, then `title`.
  `createProject(store, input)`, `updateProject(store, id, input)` → `{ok, value}|{ok:false, fields}`; a slug collision appends `-2`, `-3`… `deleteProject`; `reorder(store, col, ids)` sets `order` = index. The same functions exist for services (`deleteService` also removes the id from every project's `serviceIds`). `getSite`, `putSite`.

- [ ] **Step 1: Write failing tests:**
  - the bundle excludes unpublished projects
  - order is client → school → personal regardless of insert order
  - an empty DB returns the default site and 3 default services
  - a duplicate title gets slug `title-2`
  - deleting a service removes it from projects
  - reorder sets the order field
  - an invalid update returns `fields` and leaves the doc unchanged
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement and wire the routes from the API table. `/public/bundle` sets the `Cache-Control` header listed there.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(backend): content bundle and admin CRUD`.

### Task 4: Contact form, email, messages admin

**Files:**
- Create: `backend/lib/contact.js`, `backend/lib/email.js`
- Modify: `backend/index.js`, `backend/lib/auth.js` route wiring (real `sendEmail` for forgot-password)
- Test: `backend/test/contact.test.js`, `backend/test/email.test.js`

**Interfaces:**
- Produces: `sendEmail({to, subject, text, replyTo}, {apiKey, from, fetch}) → Promise<boolean>`. It POSTs to `https://api.resend.com/emails`, returns false on a non-2xx response or a thrown error, and returns false without calling fetch if `apiKey` is missing. It never throws.
- Produces: `submitMessage(store, input, {ip, send, now}) → {status:201}|{status:400, fields}|{status:429}`:
  - honeypot `website` non-empty → returns 201 but stores nothing
  - rate limit via `store.incr('contact:'+ip, 3600000)`: more than 5 per hour → 429
  - otherwise validates, inserts with `handled:false, emailSent:false`, then calls `send`. On success it updates `emailSent:true`.
  - email subject: `New enquiry from {name} ({service title or "Not sure yet"})`; body lists all fields plus the admin link; `replyTo` is the client's email.
  - `listMessages` (newest first), `setHandled(id, bool)`, `deleteMessage(id)`.

- [ ] **Step 1: Write failing tests:**
  - a valid message is stored, and `send` is called with `replyTo`
  - **when `send` resolves false, the message is still stored with `emailSent:false` and the status is 201**
  - a filled honeypot gives 201 and nothing stored
  - the 6th submission in an hour from the same IP gets 429
  - an invalid email gets 400 with `fields.email`
  - `sendEmail` with no apiKey returns false without calling fetch
  - `sendEmail` with fetch rejecting returns false
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement and wire. Read the IP from `req.headers['x-real-ip'] ?? req.headers['x-forwarded-for']`, and check which header Codehooks provides.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(backend): contact form with email notification`.

### Task 5: Cloudinary signing + backup export

**Files:**
- Create: `backend/lib/uploads.js`, `backend/lib/backup.js`
- Modify: `backend/index.js`
- Test: `backend/test/uploads.test.js`, `backend/test/backup.test.js`

**Interfaces:**
- Produces: `signUpload({folder, timestamp}, {apiSecret, apiKey, cloudName}) → {cloudName, apiKey, timestamp, signature, folder}`. `signature` = SHA-1 hex of `folder=${folder}&timestamp=${timestamp}${apiSecret}` (params sorted alphabetically, per Cloudinary's signed-upload docs). Allowed folders: `portfolio/projects`, `portfolio/about`; anything else throws.
- Produces: `exportAll(store, now) → {exportedAt, site, services, projects, messages, images}`. `images` holds every unique `Image` found in projects and the site (cover, steps, beforeAfter, about.photo), deduped by `publicId`.

- [ ] **Step 1: Write failing tests:** the signature matches a known vector (compute one by hand in the test with Node `crypto`), a disallowed folder throws, and the export includes unpublished projects and messages and dedupes images.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement and wire. `/admin/backup` sets `Content-Disposition: attachment; filename="portfolio-backup-YYYY-MM-DD.json"`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(backend): cloudinary upload signing and backup export`.

### Task 6: Web scaffold, theme, fonts, layout, API client

**Files:**
- Create: everything under `web/` listed in File Structure except pages/admin bodies. That means `styles/globals.css`, `lib/api.ts`, `lib/types.ts`, `lib/projects.ts`, `components/site/{Layout,MetaBar,PillNav,ErrorState}.tsx`, `App.tsx` with routes (`/`, `/work`, `/work/:slug`, `/services`, `/about`, `/contact`, `/admin/*`, `*` → NotFound), and `public/_redirects` (`/* /index.html 200`).
- Test: `web/src/lib/api.test.ts`, `web/src/lib/projects.test.ts`, `web/src/components/site/PillNav.test.tsx`

**Interfaces:**
- Produces: `loadBundle(): Promise<PublicBundle>`. It reads `sessionStorage['bundle:v1']` if it's under 5 minutes old, otherwise fetches `${import.meta.env.VITE_API_URL}/api/public/bundle` and caches it. If the fetch fails, it falls back to a stale cache of any age, and if there's none it throws `ApiUnavailableError`. Also `useBundle() → {data, error, loading}` (React hook, one in-flight request shared across components).
- Produces: `typeLabel(t: ProjectType) → 'Client work'|'School project'|'Personal project'`; `sectionLabels(t) → {context: 'Client & context'|'The brief', results: 'The results'|'What I found / what changed'}` (`school` and `personal` use the second form); `sortProjects` (the same rule as the backend).
- Produces: `<Layout section="Work" page="02">`. It renders the MetaBar (Courier Prime, uppercase, 10px: "Vera Tornes / UX Designer" left, section centre, page number right), the PillNav, the `<main>` and a footer. `<ErrorState />` shows "Having a moment. Try again in a minute, or email vera@tinkertank.no." with a Retry button. `<PillNav items>` is a pill with a sliding white indicator that moves on route change (the transition from `work-carousel.html`: `left/width .45s cubic-bezier(.65,0,.35,1)`).

- [ ] **Step 1:** `npm create vite@latest web -- --template react-ts`. Install `react-router-dom`, Tailwind, `@testing-library/react`, `vitest` and `jsdom`. Run `npx shadcn@latest init`, then add `button input textarea select label dialog table switch tabs toast card badge dropdown-menu`. Map the shadcn CSS variables to the Global Constraints tokens (background = pearl, foreground = ink, primary = ink, primary-foreground = pearl, border = line, radius `0.5rem`, ring = slate). Load the three fonts with a single Google Fonts `<link>` in `index.html` and add the Tailwind `fontFamily` entries `sans: Inter`, `type: Courier Prime`, `hand: Caveat`.
- [ ] **Step 2: Write failing tests:**
  - `loadBundle` uses a fresh cache without calling fetch
  - it refetches after 5 minutes
  - **if fetch rejects or returns 429 and a stale cache exists, it returns the stale data**
  - **if fetch fails with no cache, it throws `ApiUnavailableError`**
  - `sortProjects` and `sectionLabels` behave as specified
  - PillNav marks the current route `aria-current="page"`
- [ ] **Step 3:** Run `npm test`. Expected: FAIL.
- [ ] **Step 4:** Implement.
- [ ] **Step 5:** Run `npm test`. Expected: PASS. Run `npm run build`. Expected: success. Run `grep -rE "font-family|fonts.googleapis" web/src web/index.html`. Expected: only the three families.
- [ ] **Step 6:** Commit `feat(web): scaffold, theme, layout, api client`.

### Task 7: Accent components + Home page

**Files:**
- Create: `components/site/{PostIt,Highlight,BeforeAfter}.tsx`, `pages/Home.tsx`
- Test: `components/site/accents.test.tsx`, `pages/Home.test.tsx`

**Interfaces:**
- Produces: `<PostIt color="butter|pink|lav|sky|…" tilt={-2..4}>`: Caveat 18px, muted background, a soft shadow, a gentle lift/rotate on hover (disabled under reduced motion), `overflow-wrap:anywhere`. `<Highlight text match>` wraps the first occurrence of `match` in a butter underline-swipe (`linear-gradient(transparent 58%, butter 58%)`). `<BeforeAfter before after caption>`: before in a dashed `muted` frame labelled "Before", after in a solid `ink` frame labelled "After". On phones they stack.
- Home matches `home-pearl.html` option A, in this order:
  1. wordmark "VERA T." in Inter 900 + "[ insight · design · improvement ]" in Courier Prime
  2. the H1 with Highlight, the subline, and a "Start a project" button → `/contact`
  3. `heroNote` as a PostIt (if set)
  4. "Before → after" from the first featured project that has `beforeAfter[0]`
  5. "What I do": services as three ruled columns linking to `/services#<id>`
  6. featured project cards
  7. the promise PostIt
  8. a closing CTA

  That's at most 2 post-its on Home.

- [ ] **Step 1: Write failing tests:**
  - Highlight wraps only the match, and renders plain text when there's no match
  - Home renders the headline and 3 services from a mocked bundle
  - the before/after section is hidden when no featured project has one
  - **Home renders `ErrorState` when `loadBundle` throws `ApiUnavailableError`**
  - Home never renders more than 3 `[data-postit]` elements
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Visual check: `npm run dev` with `VITE_API_URL` pointing to the dev backend. Compare against `home-pearl.html` A at 1280px and 375px wide.
- [ ] **Step 5:** Commit `feat(web): accents and home page`.

### Task 8: Work page carousel

**Files:**
- Create: `components/site/Carousel.tsx`, `pages/Work.tsx`
- Test: `components/site/Carousel.test.tsx`

**Interfaces:**
- Produces: `<Carousel items={Project[]} onOpen={(p)=>void} />`. Behavior and motion follow `work-carousel.html` (port its `layout()` math):
  - centre card scale 1.12; neighbours at ±230px (±150px under 600px wide), rotateY ∓38°, translateZ −120px per step; hidden beyond 2.6
  - transition `transform .7s cubic-bezier(.22,1,.36,1)`
  - drag/swipe with pointer events (no transition while dragging; snap with `round(dx/200)`)
  - ←/→ on the focused stage
  - clicking a side card centres it; clicking or pressing Enter on the centre card calls `onOpen`
  - tick buttons with `aria-label="Go to {title}"`; the active tick is 24px tall
  - each card shows cover/placeholder art, a `typeLabel` badge (school = `lav` background), the title and `resultLine`
- Work page: a `Tabs`-style toggle "Carousel | List". List is a plain grid of the same cards, and it's the default when `prefers-reduced-motion` is set. It also includes a visually-hidden `<ul>` of links for screen readers. Items come from `sortProjects`.

- [ ] **Step 1: Write failing tests:**
  - ArrowRight moves the active tick and ArrowLeft at index 0 stays at 0
  - clicking tick 3 makes card 3 active
  - Enter on the active card calls `onOpen` with that project
  - **0 items renders "Projects coming soon." and keypresses don't throw**
  - **1 item renders a single centred card and no ticks**
  - the school badge text is "School project"
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. Use `transform`/`opacity` only and set `will-change: transform`.
- [ ] **Step 4:** Run. Expected: PASS. Manual check: in Chrome DevTools Performance with 4× CPU throttle, dragging across 6 cards shows no long frames (>50ms).
- [ ] **Step 5:** Commit `feat(web): work carousel with list fallback`.

### Task 9: Project page

**Files:**
- Create: `pages/Project.tsx`, `pages/NotFound.tsx`
- Test: `pages/Project.test.tsx`

**Interfaces:**
- Consumes: `useBundle`, `sectionLabels`, `typeLabel`, `BeforeAfter`, `PostIt`.
- Section order (spec §5):
  1. title + resultLine
  2. type badge + context, labelled `sectionLabels(type).context`, showing only non-empty fields (client: Client / Industry / Role / Timeframe; school/personal: Course / Assignment / Team / Timeframe)
  3. The problem
  4. What I did (numbered steps)
  5. Before → after
  6. `sectionLabels(type).results`: up to 3 big numbers + plainWins
  7. quote
  8. postIt
  9. "Services used" links to `/services#id`
  10. next-project link

  Images use Cloudinary URLs with `f_auto,q_auto,w_<size>` inserted, plus `loading="lazy"` and width/height to avoid layout shift.
- Unknown or unpublished slug → `NotFound` ("This page wandered off.", with a link to Work).

- [ ] **Step 1: Write failing tests:**
  - a school project shows the "School project" badge, "The brief" and "What I found / what changed"
  - **a project with only title/resultLine/type/problem renders no empty headings ("What I did", "Before → after", the results heading or the quote absent) and no text "undefined"**
  - an unknown slug renders NotFound
  - results render a max of 3
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(web): project page`.

### Task 10: Services, About (ID card), Contact pages

**Files:**
- Create: `pages/{Services,About,Contact}.tsx`, `components/site/IdCard.tsx`, `web/src/assets/`. Nothing else: Vera's photo goes in via the admin/seed, not the repo.
- Test: `pages/Services.test.tsx`, `pages/Contact.test.tsx`, `components/site/IdCard.test.tsx`

**Interfaces:**
- Services:
  - the `whyUx` text first
  - then one section per service (`id` = `_id`, for anchors) with the description and the "What you get" list
  - an optional `marginNote` PostIt (max 2 on the page)
  - "See it in action" links to published projects whose `serviceIds` include it; the line is hidden when there are none
- `<IdCard about site services>` ports `about-card.html`:
  - a Courier Prime card with fields Designer (name in Caveat as the signature), Blurb, Services (titles), Based in
  - two butter washi tapes stamped "V.T." in Caveat, a CSS paperclip and a pink→butter swatch
  - `about.photo` in a white-bordered print, cropped with Cloudinary `c_fill,g_face,w_220,h_260`
  - the card straightens on hover (reduced-motion: no transform)
  - the head line is "ADAPTIVE · CREATIVE · RESPONSIBLE"
  - on phones the collage scales down, still with no horizontal scroll
- About: IdCard beside "How I work" paragraphs (`about.howIWork`) and `funFact` as a PostIt.
- Contact: a shadcn form with Name, Email, Company (optional), Service (Select: service titles + "Not sure yet" → `unsure`) and Message, plus the hidden honeypot `website` (off-screen, `tabIndex=-1`, `autoComplete="off"`).
  - submit POSTs `/api/contact`; the button is disabled while sending
  - on 201 it replaces the form with `Thanks, I'll get back to you within {replyDays} days.`
  - on 400 it shows field errors inline
  - on 429 or network failure: "Couldn't send right now. Email me at vera@tinkertank.no." The form values are kept.
  - privacy line under the form: "Your message is stored so I can reply to it. Ask me any time and I'll delete it."

- [ ] **Step 1: Write failing tests:**
  - Services hides "See it in action" for a service with no projects
  - Contact shows the thanks text with replyDays from the bundle after a 201 (mock fetch)
  - a 400 maps `fields.email` to the email input's error
  - a network failure keeps the typed values and shows the fallback email
  - the honeypot input isn't reachable by Tab
  - IdCard renders the name with the `font-hand` class and the head line text
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS. Visual check of About against `about-card.html` at 1280px and 375px.
- [ ] **Step 5:** Commit `feat(web): services, about id card, contact`.

### Task 11: Admin shell, auth screens, session handling

**Files:**
- Create: `admin/{AdminLayout,Login,Forgot,Reset,Settings}.tsx`, `admin/useAdminApi.ts`
- Test: `admin/useAdminApi.test.ts`, `admin/Settings.test.tsx`

**Interfaces:**
- Produces: `useAdminApi() → { request<T>(method, path, body?) → Promise<T>, token, login(email,pw), logout() }`. The token lives in `localStorage['admin:token']`.
  - on a 401, `request` doesn't reject. It opens the shared re-login `Dialog` and returns a promise that **retries the same request after a successful re-login**. Callers keep their form state untouched.
- AdminLayout: a sidebar with Projects · Services · Site content · Messages (with an unread count) · Settings, and a "View site" link. It's guarded: no token → `/admin/login`.
- Login, Forgot ("If that's your email, a reset link is on its way.") and Reset (reads `?token=`, new password twice, min 10).
- Settings:
  - change password
  - a "Download backup" button (GET `/admin/backup` → saves the file)
  - "Log out"

- [ ] **Step 1: Write failing tests:**
  - **a 401 on a PUT opens the re-login dialog; after login succeeds the PUT is retried once with the new token and resolves with its result**
  - a second consecutive 401 after re-login rejects with `UnauthorizedError`
  - Settings rejects mismatched new passwords client-side
  - the backup button triggers a download with the filename from `Content-Disposition`
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement with shadcn components (admin can use default shadcn density, with the Pearl tokens).
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(admin): auth screens, session recovery, settings`.

### Task 12: Admin content editors (projects, services, site, messages, images)

**Files:**
- Create: `admin/{Projects,ProjectEdit,Services,ServiceEdit,SiteContent,Messages,ImageField}.tsx`
- Test: `admin/ProjectEdit.test.tsx`, `admin/ImageField.test.tsx`, `admin/Messages.test.tsx`

**Interfaces:**
- Consumes: `useAdminApi`, the API table, `typeLabel`, `sectionLabels`.
- Projects list: a table with Title, Type badge, Published `Switch`, Featured `Switch` (switches save immediately), up/down reorder buttons (→ `/reorder`), Edit and Delete (confirm dialog).
- ProjectEdit: one form covering every `Project` field.
  - the context fields shown follow the chosen type (client vs brief fields), and the section labels preview `sectionLabels(type)`
  - repeatable rows for steps, beforeAfter, results (the add button is disabled at 3) and plainWins
  - services as a checkbox list
  - "Save" and "Save & view": the latter opens `/work/:slug` in a new tab
  - server `fields` errors show inline next to their inputs
- ServiceEdit: title, description, whatYouGet rows, marginNote. SiteContent: every `Site` field, including about (photo via ImageField), and replyDays as a number 1–30. It shows a live warning when `heroHighlight` isn't found in `heroHeadline`.
- `<ImageField value onChange folder>`:
  - POST `/admin/uploads/sign`, then a multipart POST to `https://api.cloudinary.com/v1_1/{cloudName}/image/upload` with `file, api_key, timestamp, signature, folder`
  - maps the response to `Image {url: secure_url, publicId: public_id, width, height, alt}`
  - **alt text is required**; an inline field appears after upload
  - accepts jpeg/png/webp up to 10 MB and rejects others with a message
  - shows a progress state and a Remove button
- Messages: a newest-first list showing the service title, date, an "email not sent" badge when `emailSent:false`, a Handled toggle, a Delete confirm and a `mailto:` Reply button.

- [ ] **Step 1: Write failing tests:**
  - switching type to `school` shows Course/Assignment/Team and hides Client/Industry
  - the results "Add" button is disabled at 3
  - server field errors render beside inputs
  - ImageField rejects a 12 MB file and a `.gif`
  - after a mocked upload it calls onChange with the mapped Image and requires alt text before the form's Save is enabled
  - Messages shows the "email not sent" badge
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat(admin): content editors and image upload`.

### Task 13: Deploy, seed, guide for Vera

**Files:**
- Create: `backend/scripts/seed.js` (a one-off run by the builder: calls `POST /setup`, then admin PUT/POSTs to create default site content, the 3 default services and 3 clearly-placeholder projects: one client, one school, one personal, unpublished except one of each so the layout can be checked), `docs/vera-guide.md`
- Modify: `README.md` (deploy and env steps for the builder)

- [ ] **Step 1:** Backend: `coho deploy`; set the env vars from the API section (`--encrypted` for secrets; `SITE_ORIGIN` = the pages.dev URL plus `https://veratornesportfolio.no`).
- [ ] **Step 2:** Cloudflare Pages: connect the repo or upload `web/dist` with root `web`, build `npm run build`, output `dist`, env `VITE_API_URL`. Expected: the site loads at `*.pages.dev`.
- [ ] **Step 3:** Run the seed with Vera present so she types her own password. Upload `/Users/vera/Downloads/vera.png` through the admin's About photo field (alt: "Vera Tornes"). Expected: the About ID card shows her photo.
- [ ] **Step 4: End-to-end smoke on the live URLs:**
  - every public page at 375px and 1280px
  - submit the contact form → an email arrives at vera@tinkertank.no and the message shows in the admin
  - forgot password → an email arrives → reset works
  - the DevTools Network tab shows exactly 1 request to the Codehooks host on a fresh load of Home → Work → a project (sessionStorage cache)
  - no image requests to Codehooks
- [ ] **Step 5:** Write `docs/vera-guide.md` in plain language: logging in, adding a project, school vs client, publishing and featuring, alt text, messages, changing or forgetting the password, downloading a backup, and "when the domain is registered, ask your builder to connect it". There are no terminal commands in it.
- [ ] **Step 6:** Commit `chore: deploy config, seed, guide`.

**Later (not in this plan; needs Vera to register the domain first):** add veratornesportfolio.no to Cloudflare Pages, verify it in Resend, and switch `MAIL_FROM` to `Portfolio <noreply@veratornesportfolio.no>`.
