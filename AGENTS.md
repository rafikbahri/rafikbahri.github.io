# AGENTS.md

Personal blog of Rafik Bahri, served at **https://rafikbahri.com** (and `www.rafikbahri.com`), mirrored at **https://rafikbahri.github.io**.
It is a static [Astro 7](https://astro.build) site (based on the *astro-micro* theme) with MDX, Tailwind CSS 4 and Pagefind search, hosted on **Cloudflare Pages** and **GitHub Pages**.

## Commands

| Command           | What it does                                            |
| ----------------- | ------------------------------------------------------- |
| `npm ci`          | Install dependencies from `package-lock.json`           |
| `npm run dev`     | Local dev server at http://localhost:4321               |
| `npm run build`   | `astro check` (type check) then `astro build` → `dist/` |
| `npm run preview` | Serve the built `dist/` locally (needed to test search) |

Always run `npm run build` before committing: it is exactly what CI runs, and it fails on frontmatter that does not match the content schema.

When Astro detects it is run by an AI agent (for example Claude Code), `astro dev` and `astro preview` start in the background and return immediately. Stop them with `npx astro dev stop` / `npx astro preview stop`; `status` and `logs` work the same way. Run in a terminal or in CI, they stay in the foreground as usual.

## Git conventions

- Never commit directly to `master` (every push to it deploys to production). Work on a branch, e.g. `docs/...`, `fix/...`, `feat/...`.
- Commit messages are short, one line, in Conventional Commits style: `<type>: <summary>`, e.g. `fix: Set site URL to rafikbahri.com`, `docs: Add AGENTS.md`, `ci: ...`, `feat: ...`.
- Do not add `Co-Authored-By` trailers or any other attribution lines to commits, and never add "Generated with Claude Code" (or similar) to pull request descriptions.
- Commit as `Rafik Bahri <rafikbahri.insat@gmail.com>`. The global git config uses a work email that is not linked to the `rafikbahri` account, so this repo sets `user.email` in its local `.git/config`; check with `git config user.email` in a fresh clone.
- Commits must be GPG-signed.
- Pin every GitHub Action in `.github/workflows/` to a full commit SHA with the version as a comment, e.g. `actions/checkout@<40-char sha> # v7.0.1`. Never use a bare tag like `@v7`. Resolve the SHA with `gh api repos/<owner>/<repo>/git/ref/tags/<tag>` (for annotated tags, dereference via `git/tags/<sha>`).
- Use the `rafikbahri` GitHub account for `gh` and pushes (this machine also has a work account). Check with `gh auth status` and switch with `gh auth switch --user rafikbahri` if needed.
- The default SSH key authenticates as the work account, so `git push` to the SSH `origin` is denied. Push over HTTPS with the `gh` credentials instead:

  ```sh
  git -c credential.helper= -c credential.helper='!gh auth git-credential' \
    push https://github.com/rafikbahri/rafikbahri.github.io.git <branch>
  ```

## Project structure

```
.
├── .github/workflows/ci.yml       # Pre-merge gate on pull requests: build + smoke-test the build
├── .github/workflows/deploy.yml   # CI/CD: build + deploy to Cloudflare Pages
├── .github/workflows/smoke.yml    # Scheduled Playwright smoke tests against the live sites
├── astro.config.mjs               # Astro integrations (sitemap, mdx, pagefind, astro-icon, tailwind) and heading anchors
├── infra/bootstrap/               # Terraform: Cloudflare Pages project + custom domains
├── jobs/bootstrap                 # Script that runs terraform init/plan/apply for infra/bootstrap
├── src/
│   ├── consts.ts                  # Site title, description, email, socials, homepage counts
│   ├── content.config.ts          # Content collections (blog, projects) and their frontmatter schemas
│   ├── content/
│   │   ├── blog/<NN-slug>/index.mdx   # One folder per article
│   │   └── projects/                  # Project entries (collection defined, currently empty)
│   ├── components/                # Astro components (Gallery, Callout, Giscus comments, TOC, PageFind, ...)│   ├── layouts/Layout.astro       # Base HTML layout
│   ├── pages/                     # File-based routes: /, /blog, /projects, /about, /tags, /rss.xml, 404
│   ├── lib/utils.ts               # Helpers: cn, formatDate, readingTime
│   ├── styles/global.css          # Tailwind entry + global styles
│   └── types.ts                   # Shared TS types
├── tests/smoke/                   # Playwright smoke tests (run against a deployed site, see playwright.config.ts)
├── public/                        # Static assets served from the site root (article images, favicon)
├── img/, pdf/                     # Legacy assets from the previous site (CV, certifications)
└── tsconfig.json                  # Path alias: `@/...` → `src/...`
```

Key points:

- Routing is file-based. A blog entry at `src/content/blog/00-bastion-aws-tf/index.mdx` is served at `/blog/00-bastion-aws-tf/`.
- Entries with `draft: true` are left out of production builds everywhere: their page, the home and blog lists, tags, prev/next navigation, RSS and the sitemap. In `npm run dev` they are shown everywhere except RSS, so drafts can be previewed. The rule is `import.meta.env.DEV || !post.data.draft`; keep RSS on `!post.data.draft` only.
- Article headings (`##` and below) get a `#` link to themselves, added at build time by `rehype-autolink-headings` (`astro.config.mjs`). Astro 7 renders Markdown with its own Sätteri pipeline by default, which does not run rehype plugins, so the config switches `.md` and `.mdx` back to the remark/rehype pipeline with `markdown.processor: unified({ rehypePlugins: [...] })`. Add any remark or rehype plugin there, not under the deprecated `markdown.rehypePlugins`. The link carries `data-pagefind-ignore` so the `#` stays out of search results, and the table of contents (`src/components/TableOfContents.astro`, closed by default) reads the heading text without it.
- Article comments use [Giscus](https://giscus.app) (`src/components/Giscus.astro`): one GitHub Discussion per article in the "Announcements" category of `rafikbahri/rafikbahri.github.io`, matched by page path. This requires Discussions enabled on the repo and the Giscus GitHub App installed on it; otherwise the widget shows "github.com refused to connect".
- The search index is generated at build time by `astro-pagefind` into `dist/pagefind/`. Never commit an index to `public/pagefind/` (it is git-ignored): `npm run dev` serves `/pagefind/` from `dist/` and falls back to `public/`, so a committed index makes search return stale results. In dev, search uses the index from the last `npm run build`, so rebuild to see new articles in it.
- The search box is Pagefind's default UI (`PagefindUI`), loaded from `/pagefind/pagefind-ui.js` in `src/components/Head.astro` and set up in `src/components/PageFind.astro`. `astro-pagefind` only builds and serves the index; its own `Search` component (Pagefind's newer web-component UI since v2) is not used.
- `compressHTML: true` in `astro.config.mjs` is deliberate. Astro 7's default (`'jsx'`) drops the whitespace between elements: pages look the same, but Pagefind indexes the raw text, so the tag links were glued together in search (`#aws#terraform`).

## Deployment

Production is **Cloudflare Pages**, project `rafikbahri-com`, production branch `master`.
The same build is mirrored to **GitHub Pages** (https://rafikbahri.github.io). Its canonical URLs point to `rafikbahri.com` (the `site` setting), so search engines treat Cloudflare as the primary.

### Pre-merge CI

`.github/workflows/ci.yml` runs on every pull request targeting `master` (and on manual trigger). It deploys nothing and needs no secrets (`permissions: contents: read`):

1. `build`: checkout → Node 25 → `npm ci` → `npm run build` → upload `dist/` as a run artifact (kept 7 days, downloadable from the run page for manual review).
2. `smoke` (runs only if `build` succeeded): downloads that `dist/`, serves it with `astro preview` on `http://127.0.0.1:4321`, and runs the Playwright smoke tests against it. The assertions in `tests/smoke/site.spec.ts` therefore check **the PR's own output**, not the live site.

Pushing again to a PR branch cancels the in-flight run (`concurrency`).

Keep the Node version in `ci.yml` equal to the one in `deploy.yml`. If they drift, CI stops testing what production builds. Same for `smoke.yml` and `NODE_VERSION` in `infra/bootstrap/pages.tf`. Renovate updates all of them in a single "Node.js" PR; if you change one by hand, change them all.

`master` currently has **no branch protection and no rulesets**, so these checks report on a PR but do not block merging it. To make them a real gate, mark `Build` (and optionally `Smoke test the build`) as required status checks in the repository settings.

### Continuous deployment (normal path)

`.github/workflows/deploy.yml` runs on:

- every push to `master`
- manual trigger (`workflow_dispatch`)
- a yearly cron on January 1st (rebuilds so the footer copyright year stays current)

Jobs:

1. `deploy`: checkout → Node 25 → `npm ci` → `npm run build` → `wrangler pages deploy dist --project-name=rafikbahri-com --branch=master` via `cloudflare/wrangler-action` → upload `dist/` as the GitHub Pages artifact.
2. `deploy-github-pages` (runs only if `deploy` succeeded, so both sites stay identical): publishes that artifact with `actions/deploy-pages` to the `github-pages` environment.

GitHub Pages must stay set to **Source: GitHub Actions** (`build_type: workflow`). In the default "Deploy from a branch" mode, GitHub runs its own Jekyll build on `master`, which cannot build Astro and fails (`pages-build-deployment`).

Required GitHub repository secrets:

- `CLOUDFLARE_API_TOKEN` (needs Cloudflare Pages edit permission)
- `CLOUDFLARE_ACCOUNT_ID`

So **publishing = pushing/merging to `master`**. There is no staging environment; to preview, use `npm run build && npm run preview` locally.

### Smoke tests

`.github/workflows/smoke.yml` runs every 6 hours (and on manual trigger) against both `https://rafikbahri.com` and `https://rafikbahri.github.io`. It checks that the homepage, `/blog/`, `/projects/` and `/about/` return 200, that the title, "Presentation" section, header navigation (blog, projects, about), "Latest posts" and the current-year copyright are shown, and that the about page links to the OpenPowerlifting profile. On a published article (`/blog/00-bastion-aws-tf/`) it checks that the table of contents starts closed and that headings have `#` anchors kept out of the table of contents and search. It also checks that tags render as `#tag` (skipped while no published article has tags) and that `/blog/01-taloscon-2026/` is published. A failed run means the live site is down or broken; GitHub emails the repo owner.

The same specs run pre-merge from `ci.yml`, but against the PR's local build instead of the deployed sites. That is deliberate: `smoke.yml` answers "is production up?", `ci.yml` answers "would this change break it?". `smoke.yml` has no `pull_request` trigger — running it on a PR would only re-test production.

Run them locally with `npm run test:smoke` (defaults to `https://rafikbahri.com`; set `SITE_URL` for another target, run `npx playwright install chromium` once first). Update `tests/smoke/site.spec.ts` when you change the homepage copy it asserts on.

### Manual deployment (fallback)

```sh
npm ci && npm run build
npx wrangler pages deploy dist --project-name=rafikbahri-com --branch=master
```

### Infrastructure (one-time / rarely changed)

`infra/bootstrap/` holds the Terraform (Cloudflare provider `~> 5.0`) that creates:

- the Pages project `rafikbahri-com` (production branch `master`, `NODE_VERSION=25`)
- custom domains `rafikbahri.com` and `www.rafikbahri.com` attached to the project

The DNS zone `rafikbahri.com` lives in Cloudflare. Apply with `./jobs/bootstrap` from the repo root; it expects `infra/bootstrap/prod.tfvars` (git-ignored) containing `cloudflare_api_token` and `cloudflare_account_id`. Terraform state is local and git-ignored, so do not run this from CI or from a fresh clone without the existing state: it would try to recreate the resources.

## Dependency updates

[Renovate](https://docs.renovatebot.com) keeps every versioned dependency in this repo current. Config lives in `.github/renovate.json5`.

| What | Where | How Renovate finds it |
| --- | --- | --- |
| npm packages and lockfile | `package.json`, `package-lock.json` | `npm` manager |
| Action SHA pins | `.github/workflows/*.yml` | `github-actions` manager |
| Runner images (`ubuntu-24.04`) | `runs-on:` in the workflows | `github-actions` manager |
| Node.js version | `node-version` in the workflows, `NODE_VERSION` in `infra/bootstrap/pages.tf` | `github-actions` manager + a custom regex manager; always one "Node.js" PR |
| Wrangler CLI | `wranglerVersion` in `deploy.yml` | custom regex manager reading the `# renovate: datasource=npm depName=wrangler` comment |
| Cloudflare Terraform provider and lockfile | `infra/bootstrap/providers.tf`, `.terraform.lock.hcl` | `terraform` manager |

To put another tool pinned in a workflow under Renovate, add a `# renovate: datasource=<datasource> depName=<name>` comment on the line above its version, as for `wranglerVersion`.

- It requires the **Mend Renovate GitHub App** installed on the repository. Without it the config file does nothing. Because a config file is already present, Renovate skips its onboarding PR and starts on the normal schedule.
- **If there is no "Dependency dashboard" issue, Renovate is not running.** Check that the app's installation (https://github.com/settings/installations → Renovate → Configure) includes this repository, then open the repo in the Mend Developer Portal (https://developer.mend.io): an "All repositories" install defaults to **Silent** mode, which looks up updates but creates no PRs or issues. Switch the repo to **Interactive**. The portal also shows the job logs of the last two weeks.
- Schedule: Monday 06:00–09:00 Europe/Paris. A routine week is at most three grouped PRs (minor + patch, one per ecosystem, Wrangler included with the workflow PR) plus one PR per major.
- Renovate regenerates `package-lock.json` with **npm 11** (`constraints.npm`), the major bundled with the Node version CI uses. npm 12 refuses tarball fetches by default (`allow-remote=none`) and fails on Tailwind's `@tailwindcss/oxide-wasm32-wasi` with `EALLOWREMOTE`. The same applies locally: with npm 12, run `npx npm@11 install` to change dependencies.
- A `lockFileMaintenance` PR lands on the 1st of each month. It refreshes `package-lock.json` wholesale, so transitive dependencies move even when no direct dependency did — that is where this repo actually went stale.
- Security fixes ignore the weekly window and are raised as soon as an advisory lands. Renovate reads GitHub's alerts, so **Dependabot alerts must stay enabled** in the repo's Security settings, plus OSV directly.
- Nothing automerges. Every PR is reviewed and merged by hand — merging to `master` deploys to production.
- Majors of `astro`, `@astrojs/mdx` and `@astrojs/markdown-remark` come as one "Astro major" PR: the integrations peer on the matching Astro major, so none of them installs alone. Expect code changes in that PR; read the upgrade guide at `https://docs.astro.build/en/guides/upgrade-to/v<N>/`.
- Deferred majors (currently only `typescript`, until `@astrojs/check` supports TypeScript 7) are held behind `dependencyDashboardApproval`, not `ignore`. They are listed on the **Dependency dashboard** issue with a checkbox that opens the PR on demand, and security fixes for them are still raised normally. Delete the matching `packageRules` entry when the upgrade is actually scheduled.
- Validate a change to the config before pushing — run from the repo root, it auto-discovers the file:

  ```sh
  npx --yes --package renovate -- renovate-config-validator --strict
  ```

Dependency PRs get the `ci.yml` checks (build + smoke tests on the PR's build) like any other pull request; `deploy.yml` only runs on push to `master` and `smoke.yml` on its schedule.

## Add an article

1. Create a folder in `src/content/blog/`, prefixed with the next two-digit number to keep ordering readable:

   ```
   src/content/blog/01-my-new-article/index.mdx
   ```

   The folder name becomes the URL slug: `/blog/01-my-new-article/`.

2. Add frontmatter matching the `blog` schema in `src/content.config.ts`:

   ```mdx
   ---
   title: "My New Article"
   description: "One-line summary used in listings, meta tags and RSS."
   date: "2026-10-23"
   tags: ["aws", "terraform"]   # optional, generates /tags/<tag> pages
   image: "/01-overview.png"    # optional, thumbnail shown on the homepage and /blog/ cards (file in public/)
   draft: true                  # optional, hidden from production builds while true (still shown in npm run dev)
   ---

   import Callout from "@/components/Callout.astro";

   ## Introduction
   ...
   ```

   `title`, `description` and `date` are required. Use `.mdx` when you need components, `.md` otherwise.

3. Images: put them in `public/`, prefixed with the article number (e.g. `public/01-diagram.webp`). Convert photos to WebP, 1600 px wide for landscape (1200 px for portrait), with metadata stripped so no GPS location or device info is published:

   ```sh
   cwebp -q 80 -resize 1600 0 -metadata none photo.jpg -o public/01-photo.webp
   ```

   Show them with the `Gallery` component, for one image or several. One image is shown full width and uncropped; several become a two-column grid of 4:3 thumbnails. Every image opens full size in a new tab:

   ```mdx
   import Gallery from "@/components/Gallery.astro";

   <Gallery images={[{ src: "/01-photo.webp", alt: "What the photo shows" }]} />

   <Gallery
     images={[
       { src: "/01-first.webp", alt: "…" },
       { src: "/01-second.webp", alt: "…" },
     ]}
   />
   ```

   Files in `public/` are deployed as soon as they are merged, even while the article is a draft.

4. Brand logos (GitHub, LinkedIn, ...) come from [astro-icon](https://www.astroicon.dev) with the Iconify `logos` set (`@iconify-json/logos`). Using another Iconify set means installing its `@iconify-json/<set>` package first.

   ```mdx
   import { Icon } from "astro-icon/components";

   [<Icon name="logos:github-icon" title="GitHub" class="mr-1.5 inline-block align-[-0.125em] dark:invert" />rafikbahri](https://github.com/rafikbahri)
   ```

   `title` gives the icon a name for screen readers; `dark:invert` keeps black logos visible in dark mode.

   For an icon no installed set has, astro-icon also loads SVGs from `src/icons/` (create it): `src/icons/<name>.svg` is `<Icon name="<name>" />`. An emoji works too, as on the about page's OpenPowerlifting link: wrap it in `<span aria-hidden="true" class="mr-1.5 inline-block">` so screen readers skip it and the link underline does not run under it.

5. Preview with `npm run dev`: drafts are shown there, including their tags and their place in the lists. Then run `npm run build` to validate the schema and types. A draft's components are only rendered by the production build once it is published, so before publishing, run `npm run build` once with `draft: true` removed.
6. To publish, remove `draft: true` (or set it to `false`), update any check in `tests/smoke/site.spec.ts` that expects the draft's URL to return 404, commit, and merge to `master`. CI deploys it.

## Delete an article

Prefer unpublishing over deleting if the article might come back: set `draft: true` in its frontmatter and push. The page, its tag entries and its RSS item disappear on the next deploy.

To delete it permanently:

1. Remove the article folder: `git rm -r src/content/blog/<NN-slug>/`
2. Remove its images from `public/` (they share the `<NN>-` prefix): `git rm public/<NN>-*`
3. Search for links to it from other articles: `grep -rn "/blog/<NN-slug>" src/`, and fix them.
4. Run `npm run build` to make sure nothing still references it, then commit and push to `master`.

Deleted URLs fall through to the site's `404` page. No redirects are configured; if the article was widely shared, add a `public/_redirects` file (Cloudflare Pages format, e.g. `/blog/<NN-slug>/ /blog/ 301`).

## Add or edit a page

Standalone pages (not articles or projects) are `.astro` files in `src/pages/`, served by file name: `src/pages/about.astro` is `/about/`. Wrap the content in `Layout` and `Container`, keep the page's title and description in `src/consts.ts` (like `ABOUT`), and add `class="animate"` to blocks that should fade in. Text inside `<article>` gets the same prose styling as articles.

- The header navigation is hardcoded in `src/components/Header.astro`: a new page needs a link added there by hand.
- Pages are indexed by search unless wrapped in `data-pagefind-ignore` (the listing pages are, so search only returns content).
- The about page (`src/pages/about.astro`) is checked by the smoke tests: update `tests/smoke/site.spec.ts` if you rename its heading or change the OpenPowerlifting link.

## Known gaps

- `README.md` describes the old AWS S3 / GitHub Pages hosting and is outdated.
- `public/` still contains unused theme demo images (`astro-*.jpg`, `deploy_*.svg`, ...).
