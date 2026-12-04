# 03: Catalogue data and pricing module

**Size:** M
**Status:** ready-for-agent

**What to build:** The 10-kaftan catalogue as a static data module and the
pricing module that renders MAD with approximate EUR and USD. Each kaftan has a
unique slug, Moroccan name, description, notes, MAD price, colourways with
swatches, sizes S–XL, image references from ticket 02, alt text, and an optional
editorial badge. The catalogue exposes query/filter/sort behaviour used by the
shop page. The pricing module converts from MAD at fixed illustrative rates and
formats all three currencies.

**Blocked by:** 01, 02

- [ ] Catalogue contains exactly 10 kaftans with unique slugs and valid image references
- [ ] Every kaftan has at least one colourway, all four sizes, a positive integer MAD price, and alt text on every image
- [ ] Querying by colourway and by size returns the expected kaftans; sorting by price and name is stable
- [ ] MAD formats as `MAD`/`DH` per `Intl.NumberFormat`, and EUR/USD render rounded with a "≈" prefix
- [ ] A visible "Prices are illustrative" string comes from the pricing module
- [ ] Vitest tests cover data integrity, filtering/sorting, conversion rounding, and the approximate label
- [ ] Tests fail if a slug is duplicated, an image is missing, a size is unknown, or alt text is empty
