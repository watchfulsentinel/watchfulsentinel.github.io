# watchfulsentinel.com

Personal brand site and blog, built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (copied into `themes/PaperMod`). Hosted free on GitHub Pages.

## 1. Push to GitHub

```bash
git init -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/watchfulsentinel/watchfulsentinel.github.io.git
git push -u origin main
```

## 2. Turn on Pages

Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Every push to `main` then builds and deploys automatically (see the **Actions** tab).

## 3. Point the GoDaddy domain at GitHub

In GoDaddy **DNS → Manage**:

| Type  | Name | Value                        |
|-------|------|------------------------------|
| A     | @    | 185.199.108.153              |
| A     | @    | 185.199.109.153              |
| A     | @    | 185.199.110.153              |
| A     | @    | 185.199.111.153              |
| CNAME | www  | watchfulsentinel.github.io   |

Delete any existing `@` A record that points at GoDaddy parking ("Parked"), and any existing `www` record.

Then go to **Settings → Pages → Custom domain**, enter `watchfulsentinel.com`, wait for the DNS check, and tick **Enforce HTTPS**. DNS changes can take up to a few hours.

**Verify the domain** (prevents takeover): your account **Settings → Pages → Add a domain**, then add the TXT record GitHub gives you in GoDaddy.

## Writing a post

```bash
hugo new content posts/my-new-post.md   # creates a draft
hugo server -D                          # preview at http://localhost:1313
```

Set `draft: false` (or delete the line), commit, and push.

- Add a project: `hugo new content projects/<repo-name>.md` (uses the project template), or create the file on GitHub.
- Images: put them in `static/images/` and reference them as `/images/name.png`.
- Edit menu, social links, and the homepage blurb in `hugo.yaml`.
- Brand colors: `assets/css/extended/brand.css`.

Local preview needs Hugo **extended v0.158+** (`winget install Hugo.Hugo.Extended` on Windows).

## Brand (SentinelSam)

- Header logo: `static/images/brand/sentinelsam-mark.svg` (set by `params.label` in `hugo.yaml`)
- Favicons: `static/favicon.*`, `static/apple-touch-icon.png`, `static/android-chrome-*.png`
- Social share image: `static/images/brand/og-image.png`
- Full logos for docs, LinkedIn and slides: `static/images/brand/sentinelsam-logo-light.svg` / `-dark.svg`

## Levels, AI notes and next steps (front matter)

```yaml
levels: [L2]                # L1 New to this · L2 Practitioner · L3 Engineer · L4 Expert
last_verified: 2026-12-04   # shows "✓ Verified Dec 2026"
ai_assist: "Editor mode. AI drafted from my lab notes; I rewrote and verified it."
next: { title: "Next lesson title", url: "/lab-notes/next-lesson/" }
```

Lab Notes go in `content/lab-notes/`, Ninja Path lessons in `content/ninja/`, other posts in `content/posts/`.
Keep unfinished drafts in the private Upskilling Ninja repo (`site-drafts/`), not here: this repo is public.

## Comments (Giscus) — one-time setup

1. Repo **Settings → General → Features**: tick **Discussions**, and create a category named **Q&A**.
2. Install the Giscus app: https://github.com/apps/giscus (choose only this repo).
3. Open https://giscus.app, enter `watchfulsentinel/watchfulsentinel.github.io`, pick the **Q&A** category, and copy `data-repo-id` and `data-category-id` into `params.giscus` in `hugo.yaml`.

## Analytics — one-time setup

Use one: Cloudflare Web Analytics (free, no cookies) → paste the site token into `params.analytics.cloudflareToken`;
or GoatCounter (free for personal sites) → paste your code into `params.analytics.goatcounterCode`.
