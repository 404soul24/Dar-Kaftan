# 01: Project scaffold and test harness

**Size:** S
**Status:** ready-for-agent

**What to build:** A runnable, testable skeleton for the static storefront: a
`package.json` with `type: module`, `test` and `dev` scripts, Vitest installed,
the folder layout for pages, modules, styles, and local images, a `.gitignore`,
and a short README stub. Add one config module holding the brand name, demo
notice text, and placeholder contact details, consumed by a footer later. The
point is that `npm test` and a static server both work before any feature code
lands.

**Blocked by:** None (can start immediately)

- [ ] `npm install` and `npm test` succeed from a clean checkout
- [ ] `npm run dev` serves the repo root over HTTP and a placeholder page loads
- [ ] The config module exposes brand, demo notice, and contact placeholders; a Vitest test asserts those values are present and non-empty
- [ ] `.gitignore` excludes `node_modules/` and test output
- [ ] README states how to run, test, and serve the site
- [ ] No framework, bundler, or build step is introduced
