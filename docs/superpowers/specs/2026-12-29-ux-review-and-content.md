# UX review and content inventory

Date: 2026-12-29. Reviewed: `prototype/index.html` (notebook v29) at 375, 768, 1024 and 1440px.

## UX review

Ordered by impact on the two goals, "see my work" and "work with me".

### Must fix before launch

1. **Links that go nowhere useful.** "Case study →" on Work, the client cards on Clients and the three project cards on Home all go to `#work`. The client never reaches the actual project. This breaks the "nothing looks clickable but isn't" rule. Each project needs its own page, and every card should link to it.
2. **Placeholder content is visible.** The two client quotes show "[A short quote … To be supplied.]". The results on the project cards (+38% sales, −50% tickets, 5 of 5 testers) were written as examples and must be replaced with real, sourced numbers or removed.
3. **The contact form doesn't send.** It needs:
   - a backend (Codehooks + Resend)
   - a loading state on "Send letter"
   - a clear error message with a retry option
   - spam protection (a honeypot field, plus a rate limit)
   - a short privacy line saying what happens to the message (GDPR)

   The envelope animation should only play once the message has actually been sent.
4. **No sharing previews.** The site has no meta description, social preview image (OG image) or favicon. Clients will mostly arrive from a link in a LinkedIn message or an email, so the preview is the first impression.
5. **Content is hidden from search engines.** All page text lives inside JavaScript. The real build has to render it as HTML, with one real URL per page (`/work`, `/work/checkout-rebuilt`, …), so search engines, link previews and screen readers can read it.
6. **Phone tab row is cut off.** At 375px the last tab reads "● CONT…". It looks broken rather than scrollable. Either fit all six tabs (shorter labels or two rows) or add a clear scroll hint.

### Should fix

7. **About photos have no alt text.** The photo-booth strip shows three copies of the photo with no `alt`. Give the first one alt text and mark the others as decorative (`alt=""`).
8. **"What I do" chips aren't specific.** They all open Services in general. They should open the matching service row.
9. **Contact heading.** The page's main heading is "what do you need?" in lowercase. A screen-reader user arriving on the page hears no "Contact". Keep the visual, but make the page heading "Work with me" or "Contact", with the question as a subheading.
10. **"Close ↺" on Contact** takes you back to the closed cover. The label and icon don't say that. Use "Back to cover" or drop the control.
11. **Monospace body text.** Long paragraphs in DM Mono are slower to read. This links to the open font question: a rounded sans for body text would help.
12. **Prototype-only controls.** The cover colour picker has to be removed for launch.

### Check in the real build

These were not verified in the prototype:
13. Page turns with the keyboard: arrow keys, tab order following the visible page, and focus moving to the new page's heading.
14. Reduced motion: the CSS has a `prefers-reduced-motion` rule. Check that the page curl, tear-off strips and envelope all respect it.
15. Tear-off strips: you can pick more than one, untick one, and use them with the keyboard.
16. Load time on mobile data: the background photo, page-curl library and 3 fonts. Aim for under 2.5 s until the main content appears.

### What works

- A clear first screen: the photo, name and role, with two CTAs.
- The same "Work with me" route from every page.
- Real, honest labels ("School project").
- Touch targets of 44px or more, a working skip link, labelled form fields with autocomplete, and good contrast everywhere.

## Content inventory: all the data the site needs

Vera edits everything in the admin. **Bold** = needed for launch.

### Site (one record)
- **Name**, **title line** ("UX design portfolio"), **location** (Bergen, Norway)
- **Contact email** (where messages are sent), **LinkedIn URL**
- Employer: **TinkerTank**, **URL**, **your title there**
- **Meta description** (about 155 characters), **sharing image** (1200×630), favicon
- **Privacy line** for the contact form
- Year badge on the cover (2027)

### Cover ID card
- **Photo** (full colour), with its alt text
- **Specialty**, **Believes in**
- Works at: comes from Site
- Worked with: comes from Clients (only those marked "show on cover")

### Home
- **Headline**, with up to two highlighted words ("messy problems")
- **Intro paragraph**
- **Featured projects**: pick 3 from Projects
- Service chips: come from Services

### Projects (one record each)
- **Title**, **web address (slug)**
- **Type**: client work or school project
- **Client**: links to a Client record
- **Year**, **your role**, **duration**
- **One-line result** (the card line), **key result numbers**, each with **what was measured and where the number comes from**
- **Cover image or mockup** + alt text, **gallery screenshots** + alt text
- **The problem**, **what I did** (steps, which can reuse the Process stages), **the outcome**
- Quote: optional, links to the client's quote
- **Services used**: from Services
- **Featured** (yes/no), **order**, **published** (yes/no)

### Clients (one record each)
- **Name**, **city**: Everviz = Bergen, Guru Finans = Skien
- Map position: worked out from the city
- **Logo**, only with the client's permission
- **What I did for them**: from Services
- **Quote**, **quote author's name**, **author's role**, **permission to publish (yes/no and date)**
- **Linked project(s)**
- Show on cover (yes/no), order

### Services (one record each)
- **Number** (001.), **name**, **one-line promise**, **short description**
- Example project: optional, from Projects

### Process stages (six)
- **Stage name**, **what happens**, colour

### About
- **"My story"**: a short bio
- **3–4 photos** for the photo-booth strip, each with alt text
- **Currently card**: role and company, taken from Site
- **Experience**: role, company, years
- **Education**: school, programme, years
- **Skills and tools**, **languages**
- CV as a PDF (optional)

### Contact
- **Need options** (the tear-off strips): currently "Understand my users", "A new design", "Fix what's broken", "Not sure yet"
- **Promise note**: currently "a clear plan up front, weekly updates, no surprises"
- **Confirmation message** shown after sending, **auto-reply email text** to the sender
- **Reply time** you commit to (e.g. "within 2 working days")

### Messages (created by visitors, read in the admin)
- Name, email, selected needs, message, date sent, status (new / replied / archived)

### Admin
- Your login. Only you have one.
