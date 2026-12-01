# Syncing this site with Mihon's

This site started from [mihonapp/website](https://github.com/mihonapp/website) and has diverged
since. Like the app, it is ported by hand rather than merged: the two are separate repositories with
no shared history, and most of what upstream changes is their own content or a dependency bump.

The read-only clone lives beside the app repo at `refs/mihon-website/`. Everything is under
`website/` in that clone, so their `src/` is `refs/mihon-website/website/src/`.

The app's own ledger is `docs/dev/upstream-sync.md` in the Reikai repo. That one covers the Android
app and does not cover this site; this file is the site's half.

## What is worth taking

Structure, mechanism and generic infrastructure. Their config split, head and SEO handling, build
caching, and workflow triggers are all fair game once the branding is swapped out.

## What is not

Mihon content (their forks list, their news posts, their extensions page), Mihon branding, their
Algolia search (a DocSearch application we have no reason to apply for; `provider: 'local'` fits a
site this size), and Renovate dependency bumps, which are roughly half of their commit volume.

## Where Reikai is ahead, so do not port backwards

**The download page's asset discovery.** Upstream matches assets by hardcoded filename regex, one
per card, with no file sizes and no per-architecture links, so a change to their filename scheme
silently empties a card. `src/.vitepress/theme/DownloadCards.vue` matches on ABI tokens instead,
surfaces every architecture with its size, and is unaffected by a version-string change.

**Failing soft.** Upstream throws when the releases API cannot be reached, which fails the deploy.
`scripts/releases.mjs` warns and returns an empty list, so the page renders without a version. A
download page with a missing version number beats no download page.

**The changelog teaser.** Upstream renders the raw release body client side, uncapped. Ours is
flattened to plain text and capped at build time, which keeps the actual downloads on screen and
avoids rendering remote markup.

## Ledger

Newest first. "Base" is the `refs/mihon-website` SHA compared against.

| Base (mihon website) | Date | Taken | Declined |
|---|---|---|---|
| `e1eca39` | 2026-12-01 | Nothing. | **Four renovate dependency bumps (mihonapp/website#309, mihonapp/website#310, mihonapp/website#311, mihonapp/website#312), per the standing policy.** They move pnpm, `@tanstack/vue-query`, `@vueuse/core`, `element-plus`, `@types/node`, the `@typescript-eslint` pair, `@mdit/plugin-attrs`, `lint-staged` and the markdownlint pair, none of which this site declares; `vitepress` stays at 1.6.4 upstream and its three devDependencies are untouched. |
| `87696e7` | 2026-11-15 | Nothing. | **A renovate dependency bump (mihonapp/website#308), per the standing policy.** It moves pnpm, `axios`, the `@mdit` plugin set, the `@typescript-eslint` pair, `eslint` and `eslint-plugin-vue`, none of which this site declares; its three devDependencies are untouched. |
| `88db9d8` | 2026-11-12 | **Discord component embeds, as `src/.vitepress/discordEmbed.ts`: every page's head carries a `discord:component-embed` JSON card with the page title, description and per-section buttons, the download page adds the latest stable version and a relative release date, and a changelog page shows that release's notes.** The ten commits (`184a7bb`, `9caef9d`, `7b13205`, `0d05902`, `5a7d23b`, `0913984`, `b7a4c2a`, `b288236`, `954660e`, `88db9d8`) are one feature built up in steps, so they are taken as their end state. Adapted: Reikai's label, accent (the site's brand colour) and pages; buttons for home, download, changelogs, docs and FAQ, with Mihon's news and forks branches dropped since this site has neither. Notes are cut at the pipeline's `<!-->` footer through `trimFooter`, now shared from `scripts/releases.mjs` with the download page, `####` headings become bold because Discord renders three levels, and the notes shrink until the card fits Discord's 3000-byte cap instead of the card being dropped. | **Linking a Download button to one APK (`9caef9d`, still on upstream's changelog pages):** it matches `mihon-v*.apk` by filename, the hardcoded asset rule this site moved off. Every Download button opens `/download/`, the stable link `5a7d23b` already chose for the download page. **`/changelogs/latest` (`5a7d23b`):** the redirect declined on the first row; buttons name the version. **The Discord-sized generated image (`954660e`) and its media gallery:** this site generates no OG images (first row), so the static logo is a thumbnail beside the text, the shape `184a7bb` started with, and changelog cards carry none, as upstream's do not. |
| `b9efd1a` | 2026-11-09 | Nothing. | **One renovate dependency bump (mihonapp/website#306), per the standing policy.** It moves pnpm, `@tanstack/vue-query`, `element-plus` and `markdownlint`, none of which this site declares; its three devDependencies are untouched. |
| `f02f412` | 2026-11-06 | Nothing. | **Three renovate dependency bumps (mihonapp/website#301, mihonapp/website#303, mihonapp/website#304), per the standing policy.** They move pnpm, `@tanstack/vue-query`, `axios`, the `@mdit` plugin set, `@types/node`, the `@typescript-eslint` pair, `eslint` and `eslint-plugin-vue`, none of which this site declares; its three devDependencies are untouched. This site's own lock was refreshed in the same change (`npm update`, `npm audit fix`), which takes the `vue` patch the earlier declined bumps carried. |
| `ae9695a` | 2026-10-26 | Nothing. | **Two renovate dependency bumps (mihonapp/website#298, mihonapp/website#299), per the standing policy.** They move pnpm, `@tanstack/vue-query`, the `@mdit` plugin set, the `@typescript-eslint` pair, `eslint`, `markdownlint` and `markdownlint-cli`, none of which this site declares, and patch `markdown-it` and `vue`, which reach it only through VitePress's own lock. Its three devDependencies are untouched. |
| `ac03fbf` | 2026-10-12 | Nothing. | **A renovate dependency bump (mihonapp/website#297), per the standing policy.** It moves `@tanstack/vue-query`, which this site does not use. |
| `ae329d6` | 2026-10-12 | Nothing. | **A renovate dependency bump (mihonapp/website#296), per the standing policy on the rows below.** It moves pnpm, `@types/node` and the `@typescript-eslint` pair; none of this site's three devDependencies changes. |
| `3f772ad` | 2026-10-08 | Nothing. | **A renovate dependency bump (mihonapp/website#294), per the standing policy on the rows below.** It moves pnpm, `@tanstack/vue-query`, `element-plus`, `@types/node`, the `@typescript-eslint` pair, `eslint` and `stylelint`, none of which this site uses; its three devDependencies (`markdown-it-shortcode-tag`, `vitepress`, `vitepress-plugin-tabs`) are untouched. |
| `08c5edc` | 2026-09-29 | **The scoring-system line from the tracking guide (`0569379`), rebranded, in the "Tracker behavior in Reikai" block: a tracker that lets you pick a scoring system (AniList, Kitsu, MangaBaka) is scored in the one you picked.** The page is the app's `docs/guides/tracking.md`, copied in by `scripts/sync-docs.mjs`, so the edit landed in the app repository. The same commit's Bangumi and MangaBaka entries were already on this site's tracker list. | **Four renovate dependency bumps (mihonapp/website#290, mihonapp/website#291, mihonapp/website#292, mihonapp/website#293), per the standing policy on the rows below.** None of them moves `markdown-it-shortcode-tag`, `vitepress` or `vitepress-plugin-tabs`, this site's three devDependencies; mihonapp/website#291 is `@vueuse/core`, which this site does not use. |
| `0f5cedf` | 2026-09-16 | Nothing. | **A renovate dependency bump (mihonapp/website#288), which shares almost no surface with this site.** Upstream pins exact versions under pnpm; this site declares three devDependencies under npm with caret ranges, so patch bumps arrive on their own install. The only name in common is `markdown-it-shortcode-tag`, which the bump leaves at 1.1.0. Everything else it moves is either a transitive of vitepress here (`markdown-it`) or part of the `@mdit` plugin set already declined on the row below, plus `element-plus`, which this site does not use. The three known gaps under this table are unaffected. |
| `19df3f646` | 2026-09-10 | **First recorded comparison; the frontier starts here.** Took the release dispatch: upstream's `b76f197` added `repository_dispatch: types: [app_release]` to their deploy workflow so publishing an app version rebuilds the site. Ours is `app-release` and is sent by the app repo's `site-release.yml` (on a release being published, since our stable releases are created as drafts for review) and by `nightly.yml`. Also took the shape of their `config/releaseData.ts` memo-plus-disk cache as `scripts/releases.mjs`, because our two build processes were each fetching the same release list. Not a copy: theirs throws on failure and ours does not, and ours derives the newest stable from the list rather than spending a request on `/releases/latest`. | Their Beta-to-Nightly commits (`79fc510`, `0f8dc47`, `0551caf`) were already reflected here independently, including the primary and other download split. OG image generation (adds two dependencies and four bundled fonts; a static image gets most of the value). Algolia search. Their news section and RSS feed generation, which is sound but has no Reikai content to carry. Their markdown-it plugin set, since the synced docs already hand-write the attributes it would add. |

### Known gaps, closed

The three gaps the first comparison found are done (2026-09-17). Where each departs from upstream:

1. **Sitemap and head block.** VitePress's own `sitemap`, stable build only: it writes URLs without
   the base, so the `/preview/` build's would name root pages, and that build is noindex anyway.
   `buildEnd` writes a `robots.txt` naming the sitemap, since its address depends on the origin.
   `transformHead` adds a canonical link and per-page Open Graph and Twitter title, description and
   URL, as upstream's `generateMeta` does, but every page shares one static `og-image.png` rather than
   a generated image, the decline recorded on the first row.
2. **Per-version changelog pages.** Not upstream's dynamic `[tag].md` route rendering a Vue component:
   `sync-changelogs.mjs` writes one markdown page per release beside the stacked page, for the reason
   that script already gives (outline, anchors and search come from markdown). The per-version pages
   are left out of local search so a release is not indexed twice, the stacked page's headings link
   to them without changing their anchors, and the download page's changelog link opens the latest.
   Upstream's `latest` redirect was not taken: it asks GitHub from the reader's browser.
3. **Shortcode reference.** `src/sandbox/index.md`, noindex and out of search and the sitemap, as
   upstream's. Unlike upstream's hand-kept list, its table comes from a `<reference>` shortcode that
   reads the same maps `<nav>` and `<icon>` render from, so a key the app's `navigation.json` adds or
   drops shows there on the next build.
