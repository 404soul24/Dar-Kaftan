# Prices are stored in MAD and converted for display

Every **Kaftan** stores one integer price in MAD. EUR and USD are derived at
display time from fixed, clearly labelled illustrative rates, rounded to whole
units. Storing three prices per product would let them drift apart and would
imply real exchange-rate accuracy the demo does not have. The rates live in one
module so they can be changed or removed without touching catalogue data.

**Consequences:** EUR and USD displays are approximate and marked as such;
tests pin the rounding and the "approx." label rather than live rates.
