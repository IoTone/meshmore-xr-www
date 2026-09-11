# Deploying meshmorexr.iotj.cc

Hugo site, built by GitHub Actions, served by GitHub Pages on a custom domain.
Nothing generated is committed; `public/` is built in CI.

**This site is on the Play submission's critical path.** The privacy policy must
be reachable at a public URL before the app can be submitted, and that URL is
`https://meshmorexr.iotj.cc/privacy/`, rendered from `content/en/privacy.md`.
The build fails deliberately if that page does not render.

---

## 1. Where it runs

**Cloudflare Pages**, project `meshmore-xr-www`, live at
<https://meshmore-xr-www.pages.dev/>. Connected to `IoTone/meshmore-xr-www` on
GitHub; every push to `main` rebuilds.

GitHub Pages was the original plan and is not what happened. It would have
required this repo to be public, because the `IoTone` org is on the free plan
where Pages does not work on private repositories. Cloudflare Pages has no such
restriction, which is the better answer for a repo that may stay private.

Build settings, for when they need checking or recreating:

| Setting | Value |
|---|---|
| Build command | `hugo --gc --minify` |
| Output directory | `public` |
| Environment variable | `HUGO_VERSION` = `0.135.0` |

Pin `HUGO_VERSION`. Cloudflare's default Hugo is old enough to fail on this
config, and a build that works locally and fails in CI is an afternoon.

## 2. baseURL is not cosmetic

`baseURL` in `hugo.toml` is what Hugo writes into `sitemap.xml`, both RSS feeds,
and every absolute reference. It must be the address the site is **served** from,
not the one intended later.

This was wrong on the first deploy: `baseURL` still said
`https://meshmorexr.iotj.cc/`, a domain that does not resolve, so the live site
advertised a dead host in its sitemap and — worse — the **language switcher sent
readers there**, making the Japanese pages unreachable by navigation. The English
privacy policy also printed that URL as its own contact address, on the page a
Play reviewer reads.

Two changes fixed it and both should stay:

- Internal links in `layouts/` use `.RelPermalink`, never `.Permalink`, so
  navigation works at any hostname.
- `baseURL` matches the live host.

## 3. Moving to meshmorexr.iotj.cc later

DNS for `iotj.cc` is at **JetHost** (`ns1–ns4.jethostns.com`). Add:

| Type | Host | Value |
|---|---|---|
| `CNAME` | `meshmorexr` | `meshmore-xr-www.pages.dev.` |

Then in the Cloudflare dashboard: **Workers & Pages → meshmore-xr-www → Custom
domains → Set up a custom domain**. Cloudflare issues the certificate.

Then, **in one commit**, change `baseURL` in `hugo.toml` and the contact URL in
`content/en/privacy.md`. Splitting those is how the site ends up advertising one
domain and living at another.

⚠️ **The privacy URL is registered with Google Play.** Changing the domain means
updating it in the Play Console too, and keeping the old URL working — a
redirect, not a removal — until that is done. A privacy policy that 404s is a
policy violation, not a broken link.

## 4. Verifying a deploy

```bash
for u in / /privacy/ /ja/privacy/ /support/; do
  printf "%-16s " "$u"
  curl -s -o /dev/null -w "%{http_code}\n" "https://meshmore-xr-www.pages.dev$u"
done
# all four must be 200

# and nothing may point at a host we do not serve:
curl -s https://meshmore-xr-www.pages.dev/ | grep -o 'https://meshmorexr\.iotj\.cc' && echo "STALE DOMAIN"
```

## 5. Local

```bash
hugo serve            # http://localhost:1313
hugo --gc --minify    # what Cloudflare runs
```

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

## 7. What is deliberately not here

`static/CNAME` and a GitHub Actions workflow were written for the GitHub Pages
plan and have been removed. `CNAME` is a GitHub Pages mechanism — on Cloudflare
it did nothing except serve a file at `/CNAME` naming a domain the site was not
on. A stale deploy path left lying around is read as the real one by whoever
comes next.
