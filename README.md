# azrizhaziq.com

My portfolio and blog. It is a static site, written in [Blood](https://blood-lang.org) and built with
[blood-web](https://github.com/anomalyco/blood-web): a Blood program reads the content and writes every page as plain
HTML into `dist/`. Nothing but a 1.4 KB script for the "copy" buttons runs in the browser (plus Google Analytics and
the comments, when they are on).

> Blood and blood-web are both pre-alpha. The compiler and the framework are pinned (see [Versions](#versions)), so
> the site keeps building until you choose to upgrade.

## Run it

You need [mise](https://mise.jdx.dev) and Clang 16 or later (`sudo apt install clang` on Ubuntu; Blood compiles
through it). mise installs everything else.

```sh
mise install     # the Blood compiler, bun and watchexec
mise run dev     # build, then preview on http://localhost:4173, rebuilding on every change
```

| Task              | What it does                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| `mise run dev`    | Builds, serves `dist/` on <http://localhost:4173>, and rebuilds and reloads the browser when a source file changes |
| `mise run build`  | Builds the site into `dist/`                                                                                       |
| `mise run serve`  | Builds, then serves `dist/` without watching                                                                       |
| `mise run check`  | Typechecks and lints the Blood code                                                                                |
| `mise run test`   | Runs the unit tests (`site/site_tests.blood`)                                                                      |
| `mise run verify` | Builds, then checks `dist/`: every page, post and asset is there, and no local link is broken                      |
| `mise run og`     | Retakes the link-preview pictures of the three main pages (needs Chrome)                                           |
| `mise run clean`  | Removes `dist/` and `target/`                                                                                      |
| `mise run setup`  | Fetches blood-web into `.blood-web/`. The other tasks run it for you                                               |

## Where things are

| Path                                                    | What                                                                      |
| ------------------------------------------------------- | ------------------------------------------------------------------------- |
| `personal-data.json`                                    | Name, the typewriter's phrases (`whoami`), skills and side projects       |
| `contents/posts/`                                       | The blog's posts, one Markdown file each                                  |
| `public/`                                               | Copied into the site as it is: pictures, icons, fonts, `manifest.json`    |
| `site/main.blood`                                       | The build: what is read, and which pages are written                      |
| `site/pages.blood`                                      | The pages: home, side projects, blogs, a post, the 404                    |
| `site/layout.blood`                                     | What the pages share: the head (SEO tags), the top bar, the footer        |
| `site/posts.blood`, `site/code.blood`                   | Loading posts: front matter, Markdown, and code blocks with their colours |
| `site/data.blood`                                       | The shape of `personal-data.json`, and the social links                   |
| `site/styles.css`                                       | The whole look, and every animation                                       |
| `site/art/`                                             | The drawings that go into pages as inline SVG                             |
| `mise.toml`, `mise-tasks/`                              | Tools, settings and tasks                                                 |
| `workspace.blood`, `site/package.blood`, `package.lock` | Blood's project files                                                     |

## Write a post

Add `contents/posts/<date>_<slug>.md`. The date and the slug come from the file's name, so
`2026-12-30_hello-blood.md` becomes `/blogs/hello-blood/`, dated 30 December 2026.

````md
---
title: Hello Blood
description: One line for the list of posts and for link previews.
tags: blood, web
published: true
---

Markdown goes here. Raw HTML passes through, so `<kbd>ESC</kbd>` works.

```js:hello.js {1,3-4}
// `js` is the language, `hello.js` the title, and lines 1, 3 and 4 are marked.
```
````

- `published: false` keeps a post out of the site. `DRAFTS=1 mise run build` builds drafts too.
- `devto: https://dev.to/...` adds a link to the post on dev.to.
- Code is coloured for `js`, `ts`, `jsx`, `tsx`, `css` and `html`. Other languages are plain.
- A post's link preview is `public/assets/blogs/<slug>.png`, if you add one.

## Settings

They are environment variables. `BASE_URL` and `GA` are set in `mise.toml`; the secret, `DEVTO_TOKEN`, is kept in
`mise.local.toml`, which Git ignores. `DRAFTS` can be given for a single run (`DRAFTS=1 mise run build`). A value in `mise.toml` is not overridden by your
shell, so to change `BASE_URL` or `GA`, edit `mise.toml`.

| Variable      | Used by           | What                                                                                   |
| ------------- | ----------------- | -------------------------------------------------------------------------------------- |
| `BASE_URL`    | `build`           | The site's address, for canonical URLs, link previews, the sitemap and comments. Default `https://azrizhaziq.com` |
| `GA`          | `build`           | Google Analytics measurement ID. Empty means no analytics script                       |
| `DEVTO_TOKEN` | `devto`           | A dev.to API key (dev.to > Settings > Extensions). Never put it in `mise.toml`         |
| `DRAFTS`      | `build`           | `1` also builds posts with `published: false`                                          |

`mise run devto` downloads your published dev.to articles into `contents/posts/`, replacing the files of the same
name, with their embeds turned into links.

Comments are [utterances](https://utteranc.es), stored as issues in this repository. Each post looks for the issue
named by `<BASE_URL>/blogs/<slug>`.

## Deploy

`mise run verify` leaves the whole site in `dist/`. It is only static files, so any static host works.

Vercel does not have Blood or mise, so GitHub builds the site and uploads `dist/` (`.github/workflows/deploy.yml`).
A push to `master` goes to production and a pull request gets a preview URL. `vercel.json` sets the trailing-slash
redirects and the security and caching headers (Vercel ignores `dist/_headers`, which is for Cloudflare).

One-time setup:

1. Create the project at vercel.com/new (Framework: Other, no build command), then run `npx vercel link` here.
   `.vercel/project.json` holds the `orgId` and `projectId`.
2. Create a token at vercel.com/account/tokens.
3. Add the three secrets (each command asks for the value):

   ```fish
   gh secret set VERCEL_TOKEN
   gh secret set VERCEL_ORG_ID
   gh secret set VERCEL_PROJECT_ID
   ```

4. Add your domain in the Vercel project and point its DNS at Vercel.

## Versions

| What                               | Pinned in                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------- |
| Blood 0.0.26                       | `mise.toml` (`[tools]`) and `workspace.blood` (`toolchain`). Keep the two the same |
| blood-web, by commit               | `mise.toml` (`BLOOD_WEB_REV`)                                                      |
| Blood's `md` and `motion` packages | `package.lock`. Run `blood pkg update` after changing the Blood version            |

To upgrade, change the pins, then run `mise install` and `mise run verify`.

## Not done yet

- [ ] Filter `/blogs` by tag
- [ ] A timeline about myself: employment, certificates, when each side project was built
- [ ] A page listing my mess-ups
- [ ] Copy the selected skills (it needs a script or a WebAssembly island; selecting and counting are CSS)
