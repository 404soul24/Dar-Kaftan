# 05: Shop catalogue page

**Size:** M
**Status:** ready-for-agent

**What to build:** The full catalogue page: all 10 kaftans in a responsive grid
with image, name, starting price, and colour swatches. Filters for colourway and
size, a sort control (price ascending/descending, name), a result count, an
empty state with a clear-filters action, and filter state kept in the URL so a
filtered view can be linked and reloaded. Cards link to product detail.

**Blocked by:** 04

- [ ] All 10 kaftans render with image, name, MAD price, and colourways
- [ ] Colourway and size filters combine correctly; result count updates
- [ ] Sort by price and name produces the expected order
- [ ] Filter and sort state round-trips through the URL query string on reload
- [ ] No-match filters show an empty state with a working clear-filters action
- [ ] Grid is one column at 360px, two at 768px, three or four on desktop, with no horizontal scroll
- [ ] Filter controls are labelled and keyboard operable, with visible focus
- [ ] Unit tests cover combined filtering, sorting, and URL-state parsing
