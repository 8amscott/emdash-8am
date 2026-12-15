# emdash-8am

8AM Creative's toolkit for [EmDash](https://github.com/emdash-cms/emdash) sites on Cloudflare Workers. One package, four parts:

| Import | What it does |
|---|---|
| `emdash-8am` | **The 8AM admin plugin.** Settings under Plugins → 8AM, each with an on/off switch: Options opens as a settings page, Delay Captcha (Turnstile waits for the visitor's first interaction), Preview Toolbar (the editor toolbar becomes a draft preview: only on pages with unpublished changes, switch reads Preview mode, with Open in admin and Publish), Organization Schema (Organization structured data on the homepage, with the logo and profile URLs set beside it), Refresh Cache (form and plugin-settings saves clear cached pages), readable plugin names, and hiding admin items a marketing site doesn't use. |
| `emdash-8am/astro` | **Astro integration** `eightAmSite()`: blocks search crawlers on review hosts (`*.workers.dev`, localhost), lets Astro resize EmDash media into WebP srcsets, sets the edge cache rules, and types the theme's `disableremoteplayback` video attribute. |
| `emdash-8am/ResponsiveImage.astro`, `emdash-8am/chrome`, `emdash-8am/media` | **Shared code for themes:** `<ResponsiveImage>` for EmDash images, `loadChrome()` for the site-wide data each page renders (settings, menus, Options), and `mediaUrl()` / `inlineSvg()`. |
| `npx emdash-8am pull` / `push` | **Content sync** between local dev and live. Accounts, form submissions and plugin settings stay on each side. |

## Install

```bash
npm i github:8amscott/emdash-8am#v0.2.1
```

```js
// astro.config.mjs
import { cacheCloudflare } from "@astrojs/cloudflare/cache";
import { eightAmSite } from "emdash-8am/astro";
import { eightAm } from "emdash-8am";

export default defineConfig({
	// stays here: the Cloudflare adapter switches on Workers caching only when it sees this
	cache: { provider: cacheCloudflare() },
	integrations: [
		eightAmSite(),          // optional: eightAmSite({ routeRules: { ... } })
		emdash({ plugins: [eightAm(), /* others */] }),
	],
});
```

```json
// package.json scripts
"pull:live": "emdash-8am pull",
"push:live": "emdash-8am push"
```

A push replaces all content on live, so it first checks live against how it stood after the last pull or push. If anything was edited there since, it lists the edits and stops:

```
Edited on live since the last pull or push:
  ec_pages: faq changed (updated_at, page_builder)
  _emdash_menu_items: Platform added
Not pushed. Pull first (it replaces local content, so redo local edits after it), or make the change on live. --overwrite pushes anyway and replaces those edits.
```

`--dry-run` shows the same check without copying. `--yes` skips the typed confirmation but not this check. `--overwrite` pushes over the listed edits.

Pages load site-wide data in their own frontmatter, so cache tags reach the response:

```astro
---
import { loadChrome } from "emdash-8am/chrome";
const chrome = await loadChrome(Astro, { menus: { nav: "nav-menu", footer: "footer-menu" } });
---
```

## Updating a site

Bump the tag in the site's `package.json` (`#v0.2.1` → the new tag), `npm install`, commit and push.
