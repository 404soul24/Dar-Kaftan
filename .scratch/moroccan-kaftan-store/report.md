# Run report: Dar Kaftan spec and tickets

## Spec

`.scratch/moroccan-kaftan-store/spec.md`

Ten-line summary:

1. The repo is empty (one empty commit, no remote, no stack), so the storefront is self-contained at the repo root.
2. Dar Kaftan is a portfolio demo, not a live shop: no payments, accounts, backend, or real inventory.
3. Stack: static multi-page HTML/CSS/ES modules, no build step, product pages by `?slug=`, shared shell module (ADR-0001).
4. Catalogue: 10 kaftans with Moroccan names, colourways, sizes S–XL, and MAD prices with approximate EUR/USD (ADR-0003).
5. Photography: Pexels primary, Unsplash/Pixabay fallback; downloaded into the repo and credited per image (ADR-0002).
6. Cart is client-side, persisted in localStorage, lines keyed by slug + colourway + size, quantity 1–9.
7. Checkout is a validated form plus order summary, ending in prefilled email and WhatsApp handoff links; nothing is submitted to a server.
8. A visible demo notice states prices are illustrative and no order is processed; no testimonials, ratings, or fake social proof.
9. Accessibility and responsiveness are acceptance criteria: keyboard operable, real alt text, visible focus, WCAG 2.2 AA intent, no horizontal scroll at 360px.
10. Testing seams: Vitest over catalogue/pricing/cart/order modules, plus one Playwright + axe browser smoke journey.

Full assumptions (A1–A18) are in the spec. The main ones: brand placeholder
"Dar Kaftan", English copy with small RTL-safe French/Arabic accents, placeholder
owner contact details, local markdown issue tracker, and `AGENTS.md` created
because neither agent file existed.

## Tickets

Ordered blockers-first. All are `ready-for-agent`, one file each under
`.scratch/moroccan-kaftan-store/issues/`.

| #  | Title | Size | Blocked by |
|----|-------|------|------------|
| 01 | Project scaffold and test harness | S | None |
| 02 | Stock photography and credits | M | None |
| 03 | Catalogue data and pricing module | M | 01, 02 |
| 04 | Storefront shell and landing page | M | 03 |
| 05 | Shop catalogue page | M | 04 |
| 06 | Cart module and cart page | M | 03, 04 |
| 07 | Product detail and add to cart | M | 04, 06 |
| 08 | Checkout and order handoff | M | 06 |
| 09 | Accessibility and responsive hardening | M | 04, 05, 06, 07, 08 |
| 10 | Credits page, README, and portfolio polish | S | 02, 04, 09 |

Each ticket is a vertical slice with its own acceptance criteria and names the
tests it must add, so `/tdd` can take them one at a time. 01 and 02 can run in
parallel; 03 joins them; the rest follow the table.

## Stock photography sources and licences

- **Pexels — primary.** Licence: free for commercial and non-commercial use,
  attribution not required (credited anyway), modification allowed; no selling
  unaltered copies, no implying endorsement, no redistributing to other stock
  platforms. Verified during this run at https://www.pexels.com/license/ ;
  the "Moroccan Kaftan" search returns ~12.5K photos.
- **Unsplash — fallback only.** Unsplash License: free commercial use,
  attribution not required, modification allowed; no selling unaltered copies or
  compiling a competing service. Licence page could not be fetched from this
  environment (401), so it must be re-verified at implementation.
- **Pixabay — fallback only.** Pixabay Content License: free commercial use,
  attribution not required, modification allowed; licence page returned 403
  here, so it must be re-verified at implementation.

Ticket 02 requires each chosen photo's own page and licence to be checked and
recorded in `CREDITS.md` with photographer, source URL, licence, and download
date. No specific photo IDs are locked in this run because the owner was not
available to review the imagery.

## Owner decisions needed before implementation

None block the build; these change content or links only.

1. Keep the placeholder name "Dar Kaftan", or use a real brand name?
2. Which email address and WhatsApp number should the handoff links point to?
3. Is there a host (GitHub Pages, Netlify, Vercel) and URL path to target?
4. Is there an existing portfolio page this demo should link from, and what style should it match?
5. Keep the approximate EUR/USD display, or show MAD only?

## Where the docs live and commit status

- `AGENTS.md` — root agent entry point (created; neither agent file existed).
- `docs/agents/` — issue tracker, triage labels, domain-doc rules (Matt Pocock setup).
- `GLOSSARY.md` — Dar Kaftan domain vocabulary.
- `docs/adr/` — three ADRs: static no-build stack, committed stock photos, MAD-base pricing.
- `.scratch/moroccan-kaftan-store/spec.md` and `issues/01–10` — spec and tickets.

Nothing was committed, staged, pushed, or implemented. The working tree contains
only these new untracked files.
