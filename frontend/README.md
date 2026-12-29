# Planner frontend

## Requirements

Use Yarn Classic (1.x) with Node.js 20.19+ on the 20.x line or Node.js 22.12+
for Vite 7. Planner uses Frappe UI 1.1, Vue 3.5 and Tailwind CSS 3.4.
Frappe UI does not support Tailwind CSS 4 yet.

Install the locked dependencies with `yarn install --frozen-lockfile` and build
with `yarn build` from this directory.

The `postcss-selector-parser` resolution selects 6.1.6 to address
[GHSA-67xj-gfww-g738](https://github.com/advisories/GHSA-67xj-gfww-g738).
Yarn warns because Tailwind Typography still requests exactly 6.0.10.

## Local testing

Run `node --test src/utils/*.test.mjs` for unit tests. Keep Vite on loopback
when using `yarn dev`. For authenticated testing, build the app and open
`/planner` through the local Frappe site so Frappe can render the CSRF token.
Keep CSRF checks enabled.

## Resources

- [Vue 3](https://v3.vuejs.org/guide/introduction.html)
- [Vue Router](https://next.router.vuejs.org/guide/)
- [Frappe UI](https://github.com/frappe/frappe-ui)
- [TailwindCSS](https://tailwindcss.com/docs/utility-first)
- [Vite](https://vitejs.dev/guide/)
