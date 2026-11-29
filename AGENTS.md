# Agents Guide — Vidya Website

## Project Overview

This is the **Vidya** company website ([vidyasource.com](https://www.vidyasource.com)), a static site built with **Astro 7**, deployed to **Cloudflare Pages**. It showcases the company's consulting services, blog, courses, and tutorials.

Versions and dependencies are in `package.json`. Integrations and build settings are in `astro.config.mjs`.

---

## Content Collections & Schemas

All collections are defined and typed in `src/content.config.ts`. **Always respect these schemas** when adding or editing content.

---

## Key Conventions

### Components
- **Astro components** (`.astro`) are the only UI layer — the site has no React/framework islands.
- **Interactivity** uses Tailwind Plus Elements web components (`<el-autocomplete>`, `<el-popover>`, etc., registered via `TailwindElements.astro`) plus small bundled Astro `<script>` blocks (never `is:inline`; see the CSP section). No client-side framework.
- The `src/components/Images.ts` file centralizes image path helpers.

### Styling
- Tailwind CSS v4 is configured via the Vite plugin (`@tailwindcss/vite`), **not** the PostCSS plugin.
- The `tailwind.config.mjs` defines a **custom design system**: do not use arbitrary Tailwind colors — use the project's palette (`red`, `green`, `blue`, `gray`, `yellow`, `white`, `transparent`, `current`, and social brand colors).

### Images
- The build script (`astro build && cp -r src/img dist/img`) copies `src/img/` into `dist/`. Put every image under `src/img/`.
- Blog/course/tutorial images are referenced by path string in frontmatter (e.g., `/img/blog/my-image.webp`). The file is at the same path under `src/img/`. There is no `public/img/`.

### SEO & Schema
- Use the `<VidyaSEO>` component for page-level SEO metadata.
- Structured data (JSON-LD) is passed via the `schema` prop on `<Page>`. Base organization schema is in `src/components/vidyaSchema.json`.

---

## Development

- Inside the devcontainer the dev server and the preview server must bind to `0.0.0.0`, so that port `4321` is reachable from the host: run `npm run dev -- --host` and `npm run preview -- --host`.
- Build with `npm run build`, never bare `astro build`: the npm script also copies `src/img/` into `dist/`. Preview the build with `npm run preview`.
- Type-check with `npx astro check`. No npm script exists for it.
- The devcontainer runs Node 22 (`.devcontainer/devcontainer.json`). Keep code and dependencies compatible with it.

---

## Deployment

- **Target**: Cloudflare Pages (static output). Build output directory is the flat `dist/`.
- No adapter: the site is fully static, so Astro builds directly to `dist/` (no `@astrojs/cloudflare`, no `dist/client` + `dist/server` split). If SSR is ever needed, re-add the Cloudflare adapter and point the Pages output directory at `dist/client`.
- Response headers come from one typed module, `src/security/headers.ts`. An Astro integration (`src/security/cloudflare-headers.ts`) renders it into `dist/_headers` on every build, and the Pages Function middleware attaches the same headers to every response it returns, because Cloudflare does not apply `_headers` to Function responses. There is no hand-written `public/_headers`.
- No server-side rendering — all pages are pre-rendered at build time.
- Two Pages Functions run on Cloudflare: `functions/api/contact.ts` delivers the contact form by email, and `functions/_middleware.ts` does HTTP content negotiation and header decoration for every page route. `public/_routes.json` keeps static assets and the machine-readable twins out of the Function so they cost no invocation.

---

## Security headers and Content-Security-Policy

- The CSP in `src/security/headers.ts` allows **no inline scripts**. Every `<script>` must be a bundled Astro script (no `is:inline`, no `define:vars`, no `set:html`), and `vite.build.assetsInlineLimit` is `0` so Astro never inlines a small bundle back into the HTML. Server values a script needs go in a `<meta>` tag the script reads (see `Analytics.astro`).
- The only external script origins are Google Analytics, Cloudflare Turnstile, the Cloudflare Web Analytics beacon, and Twitter's widget loader.
- Google Analytics sends hits to several hosts, and `connect-src` must list all of them (`*.google-analytics.com`, the bare `analytics.google.com`, `*.g.doubleclick.net`, `www.google.com`). `gtag` must push the `arguments` object to `dataLayer`, never a rest-parameter array, or gtag.js ignores every command.
- Cloudflare's bot-detection (JS detections) snippet is an inline script with a different hash on every request. The CSP cannot allow it without `'unsafe-inline'`, so turn JavaScript detections off in the Cloudflare dashboard and expect a console violation until you do. A new third-party script, frame, or fetch target must be added to the policy in `headers.ts` or the browser blocks it silently.
- Styles allow `'unsafe-inline'` because Shiki code blocks, `define:vars` on `<style>`, and Tailwind Plus Elements set style attributes at runtime.
- `form-action` and `Permissions-Policy: payment` are the two lines that change when a checkout provider is added.

---

## Light and dark mode

- The `<meta name="color-scheme">` tag is the single source of truth (`src/components/ThemeInit.astro`). `light dark` follows the system, `light` or `dark` pins a scheme. There is no `.dark` class anywhere.
- CSS reads the tag with `:has()`. `src/globals.css` sets `color-scheme` on `:root` from it, and defines Tailwind's `dark:` variant with `@custom-variant dark` (system preference unless the tag pins light, or the tag pins dark). With JavaScript off the page follows the system setting.
- `public/theme-init.js` is a tiny render-blocking classic script. It only copies a stored choice (`localStorage.theme`, `light` or `dark`) into the tag before first paint. `ThemeButton.astro` stores only a choice that differs from the system, removes it when the choice matches the system, and keeps `aria-pressed` in step.
- Use `light-dark()` in component `<style>` blocks (Tailwind does not process those). Use `@variant dark { ... }` in `globals.css`. Never write `.dark` selectors.
- The theme palette changes only the light and dark variants. `gray.dark` (`#2B2D31`) is the dark page surface. `blue.dark` (`#3C628F`) is the surface for small white text. Check any new color pair against WCAG AA (4.5:1 normal text, 3:1 large text) in both modes.
- Card images sit in a fixed 16:9 frame (`GenericCard.astro`) so a picture of any shape never spills over the text below it.

## AI consumption

- The Vidya website supports consumption by ChatGPT, Claude, and Perplexity via llms.txt so that visitors can have AI evaluate Vidya.
- `src/agent/catalog.ts` is the single typed model of every page an agent can read. `llms.txt`, `llms-full.txt`, `sitemap.xml`, `rss.xml`, and the per-page twins all read it. A new content collection is one loader in the catalog and then appears everywhere.
- Every HTML page `/x/y/` has a Markdown twin at `/x/y.md` and a JSON-LD twin at `/x/y.json` (`src/pages/[...stem].md.ts` and `[...stem].json.ts`). The homepage twins are `/index.md` and `/index.json`. Each page advertises them with `<link rel="alternate">` from `src/components/MachineReadable.astro`.
- `functions/_middleware.ts` serves the twin in place when a request's `Accept` header prefers `text/markdown`, `text/plain`, or `application/json`, with `Vary: Accept`. 404s under a JSON preference are RFC 9457 `application/problem+json`. No User-Agent sniffing anywhere.
- `llms.txt` follows llmstxt.org (H1, blockquote, H2 link lists, `## Optional` last) and stays near 10 KB. `llms-full.txt` is every twin concatenated. `public/skill.md` is an Agent Skill that tells an agent how to evaluate Vidya.
- The `offers` field on courses (and the `products` collection) is the schema.org `Offer` shape. Fill it in and the price and purchase link show up in JSON-LD, the twins, and `llms.txt` with no further code.
- The hero headline and the `llms.txt` summary are the same constants in `src/agent/site.ts`, so they cannot drift.

---

## Things to Avoid

- Do **not** add new Tailwind colors outside the custom palette defined in `tailwind.config.mjs`.
- Do **not** use the PostCSS Tailwind plugin — Tailwind is loaded via the Vite plugin.
- Do **not** add server-rendered (`output: 'server'`) pages — the site is fully static.
- Do **not** skip the `author`/`instructor` reference fields in blog/course frontmatter — they must match a valid slug in `src/content/staff/`.
- Do **not** create `public/img/`. Every image, including one referenced in frontmatter, lives under `src/img/`.
