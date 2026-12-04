# 06: Cart module and cart page

**Size:** M
**Status:** ready-for-agent

**What to build:** The client-side cart: pure transitions (add, set quantity,
remove, clear, count, subtotal), a defensive localStorage adapter under one
versioned key, and the cart page. The page lists each line with thumbnail, name,
colourway, size, quantity stepper, remove action, and line total, plus subtotal
in MAD with approximate EUR/USD and a continue-shopping link. A header count
appears on every page, and cart changes are announced politely.

**Blocked by:** 03, 04

- [ ] Adding the same slug, colourway, and size merges into one line; a different size or colourway creates a separate line
- [ ] Quantity is clamped to 1–9; removing the last line shows the empty-cart state
- [ ] Cart survives reload and navigation between pages
- [ ] Malformed or outdated stored cart data is discarded without breaking the page
- [ ] Header count reflects total quantity on every page
- [ ] Cart page shows line details, subtotal in MAD, and approximate EUR/USD
- [ ] Quantity and remove controls are keyboard operable with visible focus
- [ ] Cart changes are announced in a polite live region
- [ ] Unit tests cover merging, clamping, removal, totals, and corrupted-storage recovery
