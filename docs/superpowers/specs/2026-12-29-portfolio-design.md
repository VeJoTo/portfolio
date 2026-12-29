# UX Portfolio: Design

Date: 2026-12-29
Owner: Vera Tornes (UX designer)
Domain (to be registered by Vera): veratornesportfolio.no

Statements marked **[builder's call]** were decided by Claude during design and haven't been explicitly confirmed by Vera. Everything else came from Vera.

## 1. Intent and the why

The site is for winning **clients**, not for job hunting. Vera's last client signed on her boss's word because she had no portfolio, and the client didn't really understand what UX is worth. The site has to:

1. **Vouch for Vera when nobody else is in the room.**
2. **Make UX visible and understandable** to clients who don't speak design.

Success: a prospective client closes the site **reassured that Vera will do an incredible job**.

The site should make clients feel Vera is **adaptive, creative and responsible**.

## 2. Goals, non-goals, anti-goals

**Goals**
- Lead with outcomes in plain language (results, before→after), not design jargon or process artifacts.
- Explain what Vera offers in client terms (Services page).
- Make it easy to get in touch.
- Let Vera add and edit projects and services **without touching code**.

**Non-goals**
- No Norwegian version or language switcher. The site is **English only**.
- No multi-user admin, sign-up or public accounts.
- No blog.

**Anti-goals (a failure even if it works)**
- **It must never feel messy.** The post-it theme is seasoning: if any page looks like a cluttered sticky-note board or a gimmick, it has failed.
- Hiding the nature of school projects. They must be **clearly labeled**.
- Clients noticing the decoration before the results.

## 3. Constraints and decided "how"

- **Everything runs on free plans** (Vera's decision). Traffic will be low, since only potential clients will visit.
- **Backend: Codehooks.io, free plan** (Vera's decision). Vera already has a Codehooks account. It stores projects, services, site content and contact messages, and serves the API. Free-plan limits as listed on codehooks.io in Dec 2026: 1 request/sec, 500/day, 150 MB database, 1 GB files, no custom domain.
- **Website hosting: Cloudflare Pages, free** (approved by Vera). It serves the built React app and gets the custom domain.
- **Images: Cloudinary, free plan** (approved by Vera). Uploaded from the admin, then stored and served by Cloudinary so image loads never touch the Codehooks rate limit. Only image URLs are stored in Codehooks.
- **Request budget**: the public site loads all published content in **one bundled request per visit**, cached in the browser for the session (with stale-while-revalidate where possible), and degrades gracefully with a friendly message if the API is rate-limited. The admin may make more calls, since it has one user.
- **Front end: React built with Vite [builder's call]**, a client-side app that reads content live from the Codehooks API, so published edits appear without a rebuild.
- **UI components: shadcn/ui with Tailwind CSS** (Vera's decision). It's used throughout the admin (forms, tables, dialogs) and as the base for public-site components. On the public site it must be **re-themed to the notebook tokens in §6** so it never looks like default shadcn. Known tradeoff: weaker SEO than a pre-rendered site. Acceptable because most traffic will arrive through direct links.
- **Contact notifications** are emailed to **vera@tinkertank.no**.
- **Email sending: Resend [builder's call].** Vera creates the account and supplies the API key, which is stored as a Codehooks secret. **Vera registers the Resend account with vera@tinkertank.no [builder's call]**, so notifications can go to that address from Resend's default sender at launch, before any domain is verified. Once veratornesportfolio.no is registered, verify it in Resend and send from `noreply@veratornesportfolio.no` with reply-to set to the client's address. No DNS changes to tinkertank.no.
- **Deadline:** none, as soon as possible.
- **Domain:** veratornesportfolio.no, not registered yet; Vera registers it. Until then the site runs on the free `*.pages.dev` address. Connecting it to Cloudflare Pages is a later setup step done by the builder.

## 4. Site structure — the portfolio is a notebook

**Reference prototype:** `prototype/index.html` (in the repo) (open it in a browser). It supersedes every earlier mockup. Where this document and the prototype disagree, this document wins.

### The notebook frame
- **It opens closed.** Landing on the site (no section in the URL) shows the **closed notebook cover**, which is not a gate:
  - The cover holds Vera's **ID card**: "PORTFOLIO", "The holder of this card is a certified UX designer", "Valid: 2026 – *forever*", and handwritten answers on underlined lines (Name, Specialty, Believes in, Worked with).
  - It also has her black-and-white photo-booth photo with corner marks, a blue "V.T." rubber stamp, washi tapes and "ID No. 001".
  - **Both main actions are on the cover as ticket buttons**: "See my work" (primary, coral) and "Work with me" (dusty blue). There's also a quiet "Open the notebook →".
  - When closed, the **sections are divider tabs sticking out of the book's right edge**, and clicking one opens the book to that section.
- **Open book = spreads with page curl.** Each section is one two-page spread: a dot-grid left page and a lined right page with a red margin, spiral rings, an elastic band and page numbers.
  - Page turns use the **real page-curl library StPageFlip (`page-flip@2.0.7`)** (Vera's choice).
  - Every page has the **same fixed height**, so nothing jumps.
  - The curl must feel smooth: Vera rejected the earlier CSS fake turn as laggy.
- **Navigation, all synced to the URL hash** so deep links and the browser back button work:
  - **Top divider tabs**, one per section. The **current tab must clearly win**: raised, full colour, joined to the page and marked with a ● dot. Inactive tabs are quieter but always readable and **always clickable**.
  - **Corner arrows on every spread** ("← Home", "Clients →"). The first page goes back to the cover, and the last page offers "Close ↺".
  - **← → keys**, which are ignored while typing in a form field.
  - **Dragging a page corner.**
  - Reduced motion or phones (≤820px): pages change instantly, one page at a time, with the tabs as a sticky row on top.
- **Identity is always clear:** "Vera Tornes / UX design portfolio" at top left and a "Work with me" button at top right on every view, plus her name on the cover plate and in the page footers.
- **The two main goals win everywhere** (Vera): *see my work* and *work with me* are one click away from every page.

### Sections (in order)
1. **Home**
   - Left page: "UX designer · Norway", the headline "Hi, I'm Vera. I turn *messy problems* into products people enjoy." (the highlighted words sit on a halftone block), one supporting line, "See my work" and "Work with me" buttons, and the three services as chips.
   - Right page: "Selected work", the featured project cards (type badge, title, result), and "See all my work →".
   - There's **no "Worked with" line on Home** (Vera removed it).
2. **Work**: project cards, client work first, school projects clearly labelled, then "Like what you see? Work with me →". **[builder's call]** The earlier 3D carousel is dropped in favour of cards on the page; flag it if Vera asks for it back.
3. **Clients** ("Who I've worked with"): one business card per client, clipped into the notebook, with the client name, the services used and a quote, then "Your team could be next →". Current clients are **Everviz** and **Guru Finans**. The quotes are placeholders until Vera supplies real ones; **never invent quotes**.
4. **Services**:
   - Left page: the three services (User insight, UI design, UX improvement) and "Ask what I'd do for you".
   - Right page: **"The (process)"**, a stack of perforated stage tickets (Listen → Learn from users → Sketch & test → Design → Measure → Hand off). Clicking one opens its description, one at a time, as an accessible accordion. The stage wording is the builder's draft, for Vera to edit.
5. **About**: a CV-style page with **Vera's photo as the hero** (Vera: "the image of me is very important"), modelled on her folder reference: a punched binder strip, a "Hey there!" note card, a clipped polaroid and typed text. It includes experience in CV form (roles, companies, years), education and tools. **Content is waiting on Vera's CV details; never invent experience.**
6. **Work with me** (the old "Contact"):
   - Left page: a **tear-off flyer, "what do you need?"**, with strips for Understand my users / A new design / Fix what's broken / Not sure yet. Hovering a strip swings it sideways for readability. Clicking tears it off and flies it onto the letter as a taped "Re:" tab with an × to undo.
   - Also on the left: the "My promise" post-it.
   - Right page: **"A letter to Vera"**, with fields From (name), Email and "Dear Vera," (message) that clearly look writable (white blank, solid writing line, hint text, focus glow). There's optional typewriter clack sound, off by default.
   - On submit, the thanks message types itself out: "Thanks, I'll get back to you within X days."
   - Errors appear next to the field, and the first invalid field gets focus.
7. **Project page (case study)**: **[builder's call, pending Vera's confirmation]** It opens as its own full-width, normally scrolling document "pulled out" of the notebook, with "← Back to the notebook". A long case study can't fit a fixed-height page. Content follows §5.

### Admin (Vera only)
At `/admin`, a single account (email + password) with no sign-up. **After launch Vera manages everything only through the admin, never the terminal** (Vera's decision). So:
- The credential (a password hash) is stored in the database, not as a CLI-managed secret, and the API issues session tokens **[builder's call]**. The initial account is seeded once during setup.
- **Change password** inside the admin.
- **Forgot password**: a time-limited reset link emailed to vera@tinkertank.no.
- **Backup**: a button that downloads all content (projects, services, site content, messages) as a JSON file. Images are included or listed with download links **[builder's call]**.
- Anything that still needs a one-time technical step (connecting the domain, adding the Resend key) is done by the builder during setup, with a short plain-language guide left for Vera.
- **Projects**: list, create, edit, delete, reorder, publish/hide, featured toggle, image upload.
- **Services**: list, create, edit, delete, reorder.
- **Clients** (business cards): name, services used, quote and attribution, link to project, order.
- **Process stages**: title and description per stage, order.
- **Cover ID card**: specialty, believes in, worked with (the other fields are fixed).
- **About / CV**: intro note, experience entries (role, company, years, one line), education, tools.
- **Messages**: read incoming messages, mark them handled, and **delete them [builder's call]**. Messages are kept even if the email fails.
- **Site content [builder's call]**: hero headline and subline, hero margin-note post-it, per-service margin notes (optional field on Service), the promise text, the Services page "why UX pays off" text, About text and photo, and reply time X.

### Privacy and analytics [builder's call]
- A one-line privacy note under the contact form: what is stored, why, and that Vera can be asked to delete it.
- **No analytics at launch, and no cookies beyond the admin session**, so no cookie banner is needed. A cookie-free analytics tool can be added later if wanted.


### Later decisions (Vera, 29 Dec, after v15)
- **Cover:** terracotta (`#a8604a`) striped book cloth on computers, built like a real hardback with a front board, a page block tucked between the boards, a back board, a spine with a hinge groove and a ribbon bookmark.
  - It's centred on screen.
  - **When closed it is exactly the size of one page of the open book**, and both scale with the screen height (pages 600–780px tall).
  - Section tabs stick out of the right edge, each as long as its own label.
- **Cover buttons:** "See my work" is dark brown with cream text, and "Work with me" is cream with a dark outline, stacked. Contrast is ≥4.5:1 for text and ≥3:1 for button edges on every cover colour.
- **ID card** keeps only: PORTFOLIO, the holder line, Name, Specialty, Believes in, Worked with, the photo and the stamp. Removed: "Valid…" and "ID No. 001 · UX design · Vol. 01".
- **Vera's photo is always in full colour** (no black-and-white).
- **The last section is labelled "Contact"** in tabs, arrows and the heading. Action buttons still say "Work with me".
- **No sound anywhere.**
- **Phone (≤820px) is a top-bound spiral notepad:** one sheet per section (left and right content stacked, normal scrolling), "← Previous · 03 / 06 · Next →" at the bottom of each sheet, the sheet flips up over the spiral going forward and down going back, and the tabs become a horizontal row.
- **Page turning on computers:** a request made while a page is turning is queued and played when the turn ends, so the last click always wins. The spiral rings and elastic band hide while a page is moving.
- **No text noise (Vera):** remove any text that gives the visitor nothing, such as repeated section labels, repeated name plates, meta commentary and instructions longer than a few words. Keep text that does a job, like field labels, the one-line helper on the process tickets and the CTAs.
- **The cover holds:** PORTFOLIO, "UX designer", the photo with its stamp, then Name / Specialty / Believes in / Works at (TinkerTank) / Worked with, and two side-by-side sticker-style buttons that line up with the card's edges. There's no "Open the notebook" link, because the tabs and buttons already do that.
- **About** has a "Currently" business card: TinkerTank, UX consultant at a product studio in Bergen, with a link to tinkertank.no that opens in a new tab.
- **The closed book and the open book start at the same height**, so nothing moves when the book opens. The programmatic focus target (the book) shows no focus ring, while real controls keep theirs.
- **Palette v2 (Vera, built around a paper-envelope red):** red `#d63f36` (cover with cream stripes, wax seal, asterisk, active project marker), deep red `#a92e28`, blush `#f6c4bc`, poppy `#ee8a7c`, sky `#bfd0e0`, butter `#f2dc9f`, cream `#f1e8d7`, paper `#fbf7f0`, ink `#2b2320`. Tabs: Home cream, Work sky, Clients blush, Services butter, About cream, Contact poppy. Every tab label passes ≥6:1 contrast.
- **Background:** a summer photo of Bergen rooftops under a blue sky with the fjord behind (Pexels, Tugce Turan); Bryggen was rejected as too cliché, cropped wide with a 2px blur, warm tint and soft vignette. It's about 540 KB at 2000px and served at the right size in production.
- **Touch targets:** every clickable element is **at least 44×44px**, with **at least 8px between targets**. This is checked automatically on every view.

## 5. Project content model

| Field | Notes |
|---|---|
| Title | |
| One-line result | e.g. "Cut checkout from 6 steps to 2, +38% sales" |
| Project type | **Client work / School project / Personal project** (required). Drives the label and the field wording below. |
| Context | Client work: client (can be anonymous, e.g. "a Norwegian fintech"), industry, role, timeframe. School: **"The brief"**: course, assignment, team, timeframe. |
| The problem | In the client's language: what was wrong and what it cost. |
| What I did | Ordered steps, each with text and optional images. |
| Before → after | One or more image pairs with captions. |
| Results | 1–3 big numbers with labels, and/or plain wins. For school projects this reads **"What I found / what changed"** (test results, feedback, next steps). |
| Quote | Optional. Client, teacher or test user, with attribution. |
| Post-it note | Optional. One personal learning, shown as a post-it. |
| Services used | Links to Service records. |
| Cover image | For cards. |
| Published / Featured / Order | |

Services: title, short description, "what you get" list, order. Linked projects are derived from the projects' "services used".

## 6. Visual direction — scrapbook notebook, never messy

Built up from Vera's references (brand guideline, notebook, tear-off flyer, typewriter, vintage tickets, washi tapes, archive and ID cards, Muse studio, "fonts your audience will read", polaroids with post-its, process tickets). Take the mood, never copy anyone's brand or site.

- **Hard rules (Vera):**
  - **Never messy.**
  - **Exactly three fonts.** A check must fail if any rendered element uses a fourth, including form controls falling back to Arial.
  - **Clear hierarchy** on every view.
  - **Nothing looks clickable unless it is**, and every link looks like a button or an arrow link. **No old-style underlined blue links.**
  - **Form fields must look writable.**
  - UX quality comes first: Vera is a UX designer and the site is her proof.
- **Fonts, each with one job:**
  1. **Instrument Serif** for tight display words only: names, page and section titles, project titles, "The (process)".
  2. **DM Mono** for all reading text, labels, tabs, buttons and the form.
  3. **Nothing You Could Do** for handwriting: the ID-card answers, post-its and the signature.
- **Colour:** warm brown ink `#3d3128` on cream `#f6f1e4`. Vintage ticket accents: cream `#efe6d4`, dusty blue `#b4c0cd`, coral `#eba38c`, sage `#aab38f`, mustard `#c9ad5a`, navy ink lines `#34497a`, red `#c8564b`. The notebook cover is slate `#3b4a56`. Section tab colours: Home cream, Work blue, Clients coral, Services sage, About cream, Contact coral.
- **Scrapbook pieces, each used sparingly and never covering text:**
  - CSS washi tapes in coral gingham, black grid, navy gingham and torn kraft
  - classic **yellow square post-its** (`#f6c94e`) in pen
  - halftone highlight blocks behind key words
  - perforated ticket edges
  - one small red asterisk
  - a round rubber stamp
  - instant-print photos (Vera's own photo stays in colour)
- **Motion:** page curl, tear-off fly, stage accordion and hover lifts. Everything respects reduced motion and can be interrupted.
- **Responsive** down to 360px with no horizontal scroll, touch targets ≥44px, contrast ≥4.5:1 for text, keyboard-operable throughout.

## 7. Left to the builder
- API design, data schema details and Codehooks collection layout.
- Image resizing/delivery settings within Cloudinary.
- Vera's photo is supplied at `/Users/vera/Downloads/vera.png`. Use it on the cover ID card (black and white) and as the About hero, seeded during setup.
- Admin UI layout (keep it simple and functional).
- Spam protection (suggested: honeypot field plus rate limiting, no CAPTCHA).
- Placeholder content until Vera supplies real projects.
- Testing approach and deployment scripts.

### Update 2026-12-29 (evening)
- **Palette v3, sampled from the Bergen photo:** roof red #c9553e (cover), deep roof #9e3f2f, roof soft #e79a7f, pink house #ecc0b9, sky #a9d3e3, fjord teal #2f5f6a (handwriting), sand #dcc7a4, mist #dbe8e4, cream house #efe5d3, paper #fbf7f0, ink #2b2320. All text pairs pass 4.5:1.
- **Name:** plain "Vera Tornes / UX design portfolio" text in the top-left corner, with no card and no header CTA. The CTAs live on the cover and the pages.
- **Responsive:** 1024px and up shows the two-page book, which also sizes to fit the screen width. Below 1024px (phones and tablets) it becomes the top-bound notepad. There is no horizontal scroll, and touch targets are at least 44px at 375, 768, 1024 and 1440.
- **Cover:** a "2★27" badge under the buttons: tilted dark number cards with a stitched red felt star in place of the 0.
- **Clients:** a taped paper map of southern Norway (real coastline, Natural Earth via world-atlas) with pins for Bergen and Skien and a dashed route between them. Vera confirmed Everviz is in Bergen and Guru Finans is in Skien.
- Tear-off strips no longer swing out over the page edge, and nothing moves while a page is turning.

- UX review and full content inventory: `docs/superpowers/specs/2026-12-29-ux-review-and-content.md`.

- **Cursor:** the red felt star from the 2027 badge. Clickable things get a bigger, tilted star, text fields keep the text caret, and touch screens are unaffected.

- **Cover CTAs:** "Open the book →" (main, dark) opens on Home; a smaller pink "Work with me →" goes straight to Contact. The side tabs still jump straight to any page.
- **Name:** 42px, no glow. Below 1440px wide it gets its own row above the book.
- **Cover colour:** red only; the prototype colour picker is removed.
- **Live prototype:** https://vejoto.github.io/portfolio/ (GitHub Pages, republished on every push).
- **About CV (from Vera's LinkedIn profile PDF, 2026-12-29):**
  - Experience: TinkerTank UX designer since June 2024; Guru Finans UX consultant Jun–Oct 2026 (Skien); everviz UX consultant Oct 2024–Aug 2026 (Bergen). Plantasjen and Konow are left out on purpose (not relevant).
  - Education: HVL master in responsible innovation & entrepreneurship 2026–2028; University of Bergen bachelor in media & interaction design 2023–2026; Utrecht University exchange 2025–2026; SKAP Kreativ Folkehøyskole, creative media 2022–2023; Langhaugen, high school (dance) 2019–2022.
  - LinkedIn: https://www.linkedin.com/in/vera-tornes-a713b6263
- **Contact needs:** visitors can pick several. Options: Understand my users, A new design, UX redesign, Not sure yet.
- **Type floor:** reading text 16px, small capital labels 13px, nothing smaller.
- **Click feedback:** the star cursor itself does one spin on click (mouse only, skipped with Reduce Motion).
- Cover ID card no longer has "Believes in".

## Future ideas

- **A new book every year, on a bookshelf** (Vera, 2026-12-29). Each year gets its own notebook: 2027 is the first, and the cover year badge changes each year. Earlier years stay available as books on a shelf that visitors can pull out and flip through. Not part of the first build. To keep it easy to add later, store projects, clients and cover details with the year (edition) they belong to.
- **Fonts (updated):** Instrument Serif (headings), **Nunito** (menu, labels, buttons, body; replaced DM Mono on 2026-12-29), Nothing You Could Do (handwriting). Still exactly 3.
- **Phone menu:** below 640px wide the tabs live behind a sticky dark "Menu" button (top right). It opens a stacked list of the six coloured index tabs with "You're here" on the current page, and closes on choice, Escape or a tap outside.
- **Error prevention on Contact:** once a valid mail is sent, the need strips are locked (disabled, faded, hint says "Request sent. Thanks!"), the Re: tags lose their × buttons and Send mail can't fire twice. Invalid sends never lock anything.
