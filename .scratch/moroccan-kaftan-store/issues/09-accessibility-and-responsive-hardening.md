# 09: Accessibility and responsive hardening

**Size:** M
**Status:** ready-for-agent

**What to build:** The browser-level verification and the fixes it forces. Add
Playwright with axe, then one smoke suite that walks landing → shop → product →
add to cart → cart → checkout and asserts the handoff links exist, checks no
horizontal overflow at 360px on every page, and runs an axe scan on the main
pages. Fix every serious or critical axe finding, complete a keyboard pass
(skip link, focus order, focus visibility, no traps), audit alt text for meaning,
check contrast, and confirm reduced-motion behaviour. This ticket may change any
page; it must not add features.

**Blocked by:** 04, 05, 06, 07, 08

- [ ] Playwright and axe are installed and run from `npm test` or a documented separate script
- [ ] The smoke journey completes without console errors and reaches the checkout handoff links
- [ ] No page scrolls horizontally at 360px
- [ ] Axe reports no serious or critical violations on landing, shop, product, cart, and checkout
- [ ] Every interactive control is reachable and operable by keyboard with a visible focus state
- [ ] Every product image has descriptive alt text; decorative images are hidden from assistive tech
- [ ] Cart and add-to-cart feedback is announced politely
- [ ] Motion respects `prefers-reduced-motion`
- [ ] Any accessibility fix is verified by the suite or a written manual check
