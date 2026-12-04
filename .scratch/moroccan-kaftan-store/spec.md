# Spec: Dar Kaftan — Moroccan kaftan storefront demo

Status: ready-for-agent
Feature slug: `moroccan-kaftan-store`

## Problem Statement

The owner wants a Moroccan kaftan shop to show in their portfolio, but has no
product photography, no inventory, no payment provider, and no backend. A
portfolio piece still has to look and behave like a real storefront: a visitor
should be able to browse a believable catalogue, open a product, choose a size
and colour, build a cart, and reach a checkout that feels complete. It must be
honest about being a demo and must not pretend to take money or orders.

## Solution

A self-contained, statically served storefront named **Dar Kaftan** with 10
kaftans, real free-licence photography downloaded into the repo, prices in MAD
with approximate EUR and USD display, a client-side **Cart**, and an **Order
summary** that ends in an email or WhatsApp **Handoff**. Every photograph is
credited, every page is keyboard operable and responsive down to 360px, and a
**Demo notice** states that prices are illustrative and no order is processed.

## User Stories

1. As a portfolio visitor, I want a distinctive landing page, so that I immediately understand this is a Moroccan kaftan shop.
2. As a portfolio visitor, I want to see featured kaftans on the landing page, so that I can start browsing without hunting for the catalogue.
3. As a portfolio visitor, I want to browse all 10 kaftans in a grid, so that I can compare styles.
4. As a portfolio visitor, I want each kaftan to have a memorable Moroccan name, so that the catalogue feels authored rather than generated.
5. As a portfolio visitor, I want to filter the catalogue by colourway and size, so that I can narrow the list to what I would wear.
6. As a portfolio visitor, I want an empty-state message when filters match nothing, so that I know the difference between "no results" and a broken page.
7. As a portfolio visitor, I want to open a product page from a card, so that I can inspect one kaftan in detail.
8. As a portfolio visitor, I want to see multiple photographs of the same kaftan, so that I can judge the fabric and cut.
9. As a portfolio visitor, I want to choose a size from S–XL, so that the selection matches how clothing is actually bought.
10. As a portfolio visitor, I want to choose a colourway by name and swatch, so that I know exactly which variant I am adding.
11. As a portfolio visitor, I want to add a kaftan to my cart from its product page, so that I can assemble an outfit.
12. As a portfolio visitor, I want to add the same kaftan in a different size or colourway, so that it becomes a separate cart line rather than overwriting the first.
13. As a portfolio visitor, I want to see a cart count in the header on every page, so that I know what is in my cart while browsing.
14. As a portfolio visitor, I want to change quantity and remove lines in the cart, so that I can correct mistakes.
15. As a portfolio visitor, I want my cart to survive a page reload and navigation between pages, so that browsing does not lose my selection.
16. As a portfolio visitor, I want a clear empty-cart state with a link back to the shop, so that I am never stuck.
17. As a portfolio visitor, I want to see the subtotal in MAD with approximate EUR and USD, so that I can judge the cost.
18. As a portfolio visitor, I want a checkout form for name, contact, city, and notes, so that the handoff message contains what a shop would need.
19. As a portfolio visitor, I want inline validation on the checkout form, so that I can fix mistakes without losing what I typed.
20. As a portfolio visitor, I want the order summary to show every line, quantity, and total, so that I can check the order before sending it.
21. As a portfolio visitor, I want an "email this order" action that opens my mail client with the order prefilled, so that I can send it without retyping.
22. As a portfolio visitor, I want a WhatsApp action with the same order prefilled, so that I can use the channel I actually use.
23. As a portfolio visitor, I want the site to tell me plainly that it is a demo and no order is processed, so that I am not misled.
24. As a portfolio visitor, I want a credits page listing every photograph and its licence, so that I can verify the imagery is legitimately used.
25. As a mobile visitor, I want the layout to work at 360px with no horizontal scrolling, so that the site is usable on a normal phone.
26. As a mobile visitor, I want tap targets that are large enough and do not rely on hover, so that the store is usable with a thumb.
27. As a keyboard user, I want a skip link, visible focus states, and every control reachable in a logical order, so that I can shop without a mouse.
28. As a screen-reader user, I want meaningful alt text on every product image and labelled form controls, so that I can understand products and complete checkout.
29. As a screen-reader user, I want cart changes announced politely, so that adding or removing a line is not silent.
30. As a visitor who prefers reduced motion, I want animation minimised, so that the site does not discomfort me.
31. As the owner, I want a README with run, test, and deploy instructions, so that I can show the piece and maintain it later.
32. As the owner, I want the brand name isolated in one place, so that I can rename "Dar Kaftan" without hunting through markup.
33. As the owner, I want all photography recorded with source and licence, so that I can defend the portfolio piece's image use.
34. As a maintainer, I want the catalogue, pricing, and cart logic in small tested modules, so that changing a product or a rate does not break the shop.
35. As a maintainer, I want the demo to run without a build step, so that I can inspect and host it anywhere.

## Implementation Decisions

### Stack and shape

- Plain multi-page HTML, CSS, and native ES modules, served as static files. No
  framework, no bundler, no build output. (ADR-0001)
- Pages: landing, shop, product detail, cart, checkout, credits. Product detail
  is addressed by a `slug` query parameter so no server rewrites are needed.
- Shared header, footer, and demo notice are rendered by one small module into a
  placeholder on each page. Shared CSS lives in one stylesheet with custom
  properties for colour, spacing, and type.
- All user-facing strings are English. Moroccan flavour comes from product names
  and short French/Arabic accents; Arabic text is wrapped in an element with
  `dir="rtl"` and `lang="ar"` so mixed-direction lines render correctly.

### Catalogue

- 10 kaftans. Each has: slug, name, short description, story/notes, base price
  in MAD, list of colourways (name plus swatch hex), sizes S–XL, 1–3 image
  references, alt text per image, and an optional badge ("New", "Editor's
  pick") that is editorial only, never a fake sales claim.
- Names are Moroccan (Kaftan Nour, Kaftan Zahra, Kaftan Yasmine, …). No real
  brand names, logos, or designer references.
- The catalogue is static data. There is no inventory count, no stock status, no
  "only 2 left" urgency, and no reviews or testimonials.
- Filters are colourway and size; sorting is price ascending/descending and name.
  Filter state lives in the URL query string so a filtered view can be linked.

### Pricing

- One integer price in MAD per kaftan. EUR and USD are derived at display time
  from fixed illustrative rates in a single pricing module, rounded to whole
  units, prefixed "≈", and accompanied by "Prices are illustrative." (ADR-0003)
- Formatting uses `Intl.NumberFormat` with the correct currency code. The MAD
  value is the source of truth in the cart and order summary.

### Cart

- A cart is a list of lines: `{ slug, colourway, size, quantity }`. Quantity is
  an integer 1–9. Lines with the same slug, colourway, and size merge.
- Cart state is persisted in `localStorage` under one versioned key. Reads are
  defensive: malformed or outdated stored data is discarded, not crashed on.
- Cart operations (add, set quantity, remove, clear, totals) are pure functions
  over the cart state; a thin storage adapter handles persistence.
- The cart page shows line thumbnails, name, colourway, size, quantity stepper,
  remove action, line total, subtotal, and a continue-shopping link. The header
  shows an item count on every page.
- Adding to cart shows a short confirmation with a link to the cart and updates
  the header count. The confirmation is announced in a polite live region.

### Checkout and handoff

- Checkout is a single page: contact form (name, email or phone, city, optional
  notes), order summary, and two handoff actions. There is no payment step and
  no "place order" server call.
- Validation is inline, on blur and on submit, with accessible error messages
  tied to their fields. Required: name, at least one contact channel, city.
- The handoff builds a plain-text order summary from the cart and form, then
  opens either a `mailto:` link or `https://wa.me/?text=…`. Both are ordinary
  links, so they work without JavaScript intercepting navigation.
- After a handoff the page shows a confirmation panel explaining that the demo
  cannot confirm delivery, and offers to clear the cart. The cart is not cleared
  automatically.
- Destination address and phone number are placeholders held in one config
  module, clearly marked for the owner to replace.

### Photography and credits

- Primary source: Pexels (licence: free for commercial use, attribution not
  required, modification allowed, no selling unaltered copies, no implying
  endorsement). Unsplash and Pixabay are fallbacks only, each photo's licence
  checked on its own page before use.
- Photographs are downloaded, resized, and compressed into the repo, then
  referenced locally. No hotlinks, no base64 placeholders, no AI-generated
  product shots.
- `CREDITS.md` records, per image: local filename, photographer, source page URL,
  licence name and URL, and download date. The credits page renders the same
  data for visitors.
- Each image has real alt text describing the garment and setting, not
  "product image" and not keyword stuffing.

### Brand and content

- Brand: **Dar Kaftan**, a placeholder. It appears as a text wordmark and in one
  config module, so a rename is a single edit. No invented logo mark, no fake
  press logos, no fake social proof.
- The demo notice appears in the footer on every page and, more prominently, on
  checkout: "Portfolio demo. Prices are illustrative. No orders are processed."
- No lorem ipsum. Every description is written for the demo and says what the
  garment looks like. No customer testimonials or ratings.

### Accessibility and responsiveness

- Semantic landmarks, one `h1` per page, skip link, visible `:focus-visible`
  styles, labelled controls, `aria-live="polite"` for cart feedback, and
  `aria-current` for the active nav item.
- Colour contrast meets WCAG 2.2 AA for text and interactive states.
- Layout is mobile-first and must not scroll horizontally at 360px. Grid moves
  from one column to two to three/four as width allows.
- Motion is limited to short transitions and disabled under
  `prefers-reduced-motion`.

### Performance and metadata

- Images carry intrinsic `width` and `height`, below-the-fold images are lazy
  loaded, and the first product image is not lazy loaded.
- Each page has a unique title and meta description; the landing page has Open
  Graph tags. Favicon is a simple text monogram, not an invented brand mark.
- No third-party scripts, fonts, or trackers. System font stack.

### Repo conventions

- `npm test` runs Vitest unit tests. A Playwright smoke suite covers the browser
  journey, the 360px overflow check, and an axe accessibility scan.
- Dev server is any static file server; the README documents one command.
- Deployment is a static host upload; deployment itself is out of scope.

## Testing Decisions

Good tests here assert observable behaviour through public interfaces: a
catalogue query returns the expected kaftans, a price renders with the right
currency and rounding, a cart transition yields the expected lines and total, a
handoff URL contains the order text, and a browser journey completes. Tests must
not reach into DOM internals, private helpers, or localStorage key formatting.

Two seams are agreed:

1. **Module seam (Vitest).** The catalogue query/filter API, the pricing
   formatter/converter, the pure cart transitions, and the order-summary/handoff
   builder. This catches data drift (missing alt text, duplicate slug, unknown
   size), rounding errors, cart merge/quantity bugs, and malformed handoff text.
   It does not catch layout, focus order, or wiring.
2. **Browser seam (Playwright + axe).** One smoke suite: landing → shop → product
   → add to cart → cart → checkout → handoff links present; plus a 360px
   no-horizontal-overflow assertion and an axe scan on the main pages. This
   catches wiring, responsive breakage, and serious accessibility violations.
   It does not replace a manual keyboard and screen-reader pass.

Prior art: none. The repo is empty, so these tickets establish the first test
pattern; later tickets follow it rather than inventing a new one.

## Out of Scope

- Payments, card handling, tax, shipping calculation, and real order placement.
- Accounts, login, order history, wishlists, and saved addresses.
- Any backend, database, CMS, admin panel, or inventory management.
- Email/WhatsApp delivery, confirmation, or tracking; the demo only opens the
  visitor's client.
- Reviews, ratings, testimonials, newsletter signup, discount codes, and
  urgency/scarcity mechanics.
- Multi-language switching; only English copy with small French/Arabic accents.
- Deployment, custom domain, analytics, and integration with a portfolio index
  page (the repo currently has none).
- Product photography shot for this demo; only licensed stock is used.

## Assumptions

Recorded because the owner was unavailable. Each is a decision the brief did not
make; all are cheap to reverse before implementation starts.

- **A1 — Portfolio demo, not a shop.** No payments, accounts, backend admin, or
  real inventory. Cart is client-side; checkout ends in an order summary and an
  email/WhatsApp handoff.
- **A2 — Empty repo.** ArtsKings has one empty commit, no remote, no framework,
  no existing portfolio layout to follow. The storefront is therefore
  self-contained at the repo root.
- **A3 — Stack chosen here.** Static multi-page HTML/CSS/ES modules, no build
  step (ADR-0001), because no house stack exists and a fixed catalogue needs no
  bundler.
- **A4 — Ten products.** Within the requested 8–12, with names, S–XL, colourways,
  and MAD prices.
- **A5 — Illustrative conversion.** EUR/USD use fixed approximate rates and are
  labelled approximate; MAD is the stored price (ADR-0003).
- **A6 — Photography source.** Pexels primary, Unsplash/Pixabay fallback, all
  downloaded and credited (ADR-0002). Pexels' licence page was verified during
  this run; individual photos are selected and licence-checked at implementation.
- **A7 — Placeholder contact details.** The owner's real email and WhatsApp
  number are unknown; one clearly marked config value each is used until
  replaced.
- **A8 — Brand placeholder.** "Dar Kaftan" unless the owner supplies a name.
- **A9 — No portfolio index.** The demo is the whole repo; linking it from a
  portfolio page is left to the owner.
- **A10 — English copy.** Small French/Arabic accents only, RTL-safe, no full
  translation.
- **A11 — No social proof.** No testimonials, ratings, press logos, or "as seen
  in" claims, because they would be fabricated.
- **A12 — Accessibility bar.** WCAG 2.2 AA intent, keyboard operable, real alt
  text, visible focus, no 360px horizontal scroll.
- **A13 — Local markdown tracker.** No git remote exists, so specs and tickets
  live under `.scratch/` rather than GitHub Issues.
- **A14 — Root agent file.** Neither `AGENTS.md` nor `CLAUDE.md` existed and the
  owner could not choose; `AGENTS.md` was created as the tool-neutral default.
- **A15 — Test stack.** Vitest for module tests and Playwright with axe for the
  browser smoke, as no test tooling exists yet.
- **A16 — No deployment.** The task forbids pushing; hosting instructions are
  documented but nothing is deployed.
- **A17 — Illustrative legal text.** The demo notice and credits are honest
  statements, not legal advice; the owner should confirm the final licence
  wording before publishing widely.
- **A18 — Cart limits.** Quantity caps at 9 per line to keep the demo sane; there
  is no stock logic behind it.

## Further Notes

Open questions for the owner, none of which block implementation:

1. Is "Dar Kaftan" the name to keep, or is there a real brand name?
2. Which email address and WhatsApp number should the handoff links point to?
3. Should the demo be deployed to a specific host (GitHub Pages, Netlify,
   Vercel) and under which path?
4. Is there an existing portfolio page this should link from, and what style
   should it match?
5. Should prices be in MAD only, or is the approximate EUR/USD display wanted
   permanently?
