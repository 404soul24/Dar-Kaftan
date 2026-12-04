# 08: Checkout and order handoff

**Size:** M
**Status:** ready-for-agent

**What to build:** The checkout page: contact form (name, email or phone, city,
optional notes), inline accessible validation, order summary of every cart line
with quantities and total, and two handoff links that open email or WhatsApp
with the order prefilled. After a handoff, show a confirmation panel explaining
the demo cannot confirm delivery and offering to clear the cart. An empty cart
shows a guard state with a link back to the shop. Contact destination lives in
the config module as clearly marked placeholders.

**Blocked by:** 06

- [ ] Checkout renders the order summary and total from the current cart
- [ ] Name, at least one contact channel, and city are required; errors appear inline, are tied to their fields, and do not wipe input
- [ ] The email link is a `mailto:` URL whose body contains the full order summary and contact details
- [ ] The WhatsApp link is a `https://wa.me/?text=` URL containing the same order text, correctly encoded
- [ ] Both handoff links are ordinary anchors and work without JavaScript navigation interception
- [ ] After handoff, a confirmation panel explains no order was processed and offers to clear the cart; the cart is not cleared automatically
- [ ] Empty cart shows a guard state with a link back to the shop
- [ ] Unit tests cover order-text building, URL encoding, and required-field validation
- [ ] Page is usable at 360px and by keyboard alone
