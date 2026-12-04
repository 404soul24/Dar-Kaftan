# Static no-build storefront

The repo started empty, so the stack was chosen here. The demo is plain
multi-page HTML, CSS, and ES modules served as static files, with no framework
and no build step. A storefront with a fixed catalogue, a client-side cart, and
no backend does not need a bundler; keeping the source directly runnable makes
the portfolio piece easy to inspect, host anywhere, and hand over. Vite/React
and Astro were considered and rejected as toolchain weight without a matching
need.

**Consequences:** product pages use a query string (`product.html?slug=…`)
rather than server rewrites; shared markup is injected by a small module; tests
run against the source modules and the served pages, not a build output.
