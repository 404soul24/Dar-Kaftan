# 07: Product detail and add to cart

**Size:** M
**Status:** ready-for-agent

**What to build:** The product page addressed by a `slug` query parameter: image
gallery, name, description, story notes, MAD price with approximate EUR/USD,
colourway selector with swatches, size selector S–XL, and an add-to-cart action.
Adding shows a confirmation with a cart link and updates the header count. An
unknown or missing slug shows a friendly not-found state with a link to the
shop. Include a breadcrumb back to the shop.

**Blocked by:** 04, 06

- [ ] A valid slug renders the matching kaftan with all its images, description, price, colourways, and sizes
- [ ] Colourway and size must be chosen before adding; the control is labelled and keyboard operable
- [ ] Add to cart creates the correct line and updates the header count
- [ ] Adding the same kaftan in a different size or colourway creates a separate line
- [ ] Adding shows a confirmation that links to the cart and is announced politely
- [ ] Unknown or missing slug shows a not-found state with a link to the shop
- [ ] Gallery images have real alt text and are not lazy loaded for the first image
- [ ] Page works at 360px with no horizontal scroll
