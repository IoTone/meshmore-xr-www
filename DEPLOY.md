# Deploying meshmorexr.iotj.cc

Hugo site, built by GitHub Actions, served by GitHub Pages on a custom domain.
Nothing generated is committed; `public/` is built in CI.

**This site is on the Play submission's critical path.** The privacy policy must
be reachable at a public URL before the app can be submitted, and that URL is
`https://meshmorexr.iotj.cc/privacy/`, rendered from `content/en/privacy.md`.
The build fails deliberately if that page does not render.

---

## 1. The one decision to make first: the repo must be public

The `IoTone` org is on the **free** GitHub plan, where **Pages does not work on
private repositories**. This is not a preference; it is why the sibling site
`dianaxr-www` is private and has no Pages configured.

Make this repo **public**. Nothing here is secret — it is marketing copy, a
privacy policy that has to be world-readable anyway, and four screenshots. If it
must be private instead, skip to §7 for the alternatives.

## 2. First push

```bash
cd /Users/dkords/dev/projects/iotj/meshmore-xr-www

git add .
git commit -m "Meshmore XR site: content, layouts, and the Pages workflow"

gh repo create IoTone/meshmore-xr-www --public --source=. --remote=origin --push
```

*Done when:* `gh repo view IoTone/meshmore-xr-www --web` opens and shows 19 files.

## 3. Turn Pages on

```bash
gh api -X POST repos/IoTone/meshmore-xr-www/pages \
  -f 'build_type=workflow'
```

Or in the browser: **Settings → Pages → Build and deployment → Source: GitHub
Actions**.

The push in §2 already triggered `.github/workflows/deploy.yml`. Watch it:

```bash
gh run watch
```

*Done when:* the run is green and `https://iotone.github.io/meshmore-xr-www/`
serves the site. The custom domain is not required for this step to work — get
this far before touching DNS, so that a DNS problem later is unambiguous.

## 4. Point the domain at it

DNS for `iotj.cc` is at **JetHost** (`ns1–ns4.jethostns.com`), not at GitHub and
not at a registrar-provided panel. Add one record there:

| Type | Host | Value |
|---|---|---|
| `CNAME` | `meshmorexr` | `iotone.github.io.` |

`iotone.github.io` — the **org**, not your personal account. A CNAME to
`truedat101.github.io` will resolve and then 404, which reads exactly like a
broken build.

Then tell GitHub the domain is expected:

```bash
gh api -X PUT repos/IoTone/meshmore-xr-www/pages -f 'cname=meshmorexr.iotj.cc'
```

`static/CNAME` is already in the repo and Hugo copies it into `public/` on every
build, so the domain survives redeploys even if the setting is ever cleared.

*Done when:*

```bash
dig +short meshmorexr.iotj.cc     # → iotone.github.io. then a GitHub IP
```

DNS at a shared host can take an hour or more to propagate. Neither
`meshmorexr.iotj.cc` nor `dianaxr.iotj.cc` resolves today, so there is no
existing subdomain pattern to copy — this is the first.

## 5. HTTPS

Once DNS resolves, **Settings → Pages → Enforce HTTPS**. GitHub issues a Let's
Encrypt certificate automatically; it can take a further 15 minutes and the box
stays greyed out until the certificate exists.

*Done when:* `curl -sI https://meshmorexr.iotj.cc/privacy/` returns `200`.

Play requires the privacy policy over **https**, and a certificate that is still
provisioning looks identical to a broken site.

## 6. Afterwards

Every push to `main` rebuilds and redeploys. There is no manual step and nothing
to upload.

```bash
hugo serve            # local preview at http://localhost:1313
hugo --gc --minify    # what CI runs
```

To force a rebuild without a commit: **Actions → Deploy site → Run workflow**.

### When a real theme replaces the placeholder

`layouts/` is a deliberate minimal placeholder — no external theme, no
JavaScript, no fetched webfonts. Dropping in a theme means deleting `layouts/`
and adding the theme; `content/` is the part that stays. If the theme arrives as
a git submodule the workflow already handles it (`submodules: recursive`). If it
brings an npm build step, add a `setup-node` step before the Hugo build.

---

## 7. If the repo has to stay private

Pages is unavailable on the free plan, so pick one:

- **Cloudflare Pages** — free on private repos, builds Hugo natively, and gives
  a custom domain with HTTPS. Set the build command to `hugo --gc --minify` and
  the output directory to `public`. Closest replacement for §3–§5.
- **Netlify** — same shape, same free tier. `netlify.toml` with
  `command = "hugo --gc --minify"` and `publish = "public"`.
- **JetHost directly** — the DNS is already there, so if that account includes
  web hosting, `rsync -avz --delete public/ user@host:/path/` after a local
  build is the fewest moving parts. The cost is that deploying becomes a thing
  someone remembers to do rather than something that happens.

All three want the same two facts: build with `hugo --gc --minify`, publish
`public/`.

## 8. What I could not verify

- **No sibling site is live.** `dianaxr.iotj.cc` does not resolve either, and no
  repo in the org has Pages configured, so there is no working example in the
  account to copy. The instructions above are the standard path, not a
  reconstruction of an existing one.
- **Whether JetHost provides web hosting on this plan**, or only DNS. That
  decides whether §7's third option exists.
