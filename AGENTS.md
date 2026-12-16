# AGENTS.md — logchlai.github.io

The published GitHub Pages repository for Foundation Industrial, live at
<https://logchlai.github.io/>. It contains two halves:

| Path | What | Edit? |
| --- | --- | --- |
| `*.html`, `css/`, `js/`, `lib/`, `img/` | The old Bootstrap 5 site (served at `/`) | yes, by hand |
| `new-design/` | The new warm-Ember design (served at `/new-design/`) | **never** — generated |

There is no package.json and no build step: the files are served exactly as committed. There is no test suite.

## `new-design/` is generated output

It is exported by the Hono app in the sibling `my-site/` folder of the private workspace repo
`github.com/logchlai/foundation-sites`. To change it:

```powershell
cd ..\my-site
npm run typecheck
npm run build:static
Copy-Item .\dist-static\new-design\* ..\logchlai.github.io\new-design\ -Recurse -Force
```

Stop any static server serving `dist-static/` before building; Windows fails with `EBUSY` otherwise.

- Do not hand-edit anything inside `new-design/`; the next export overwrites it.
- Do not delete the folder before copying — it contains a tracked `README.md`. Copy over it.
- Design conventions, palette and copy rules live in `../AGENTS.md` and `../HANDOFF.md`.

If this repo was cloned on its own (without the workspace), the source lives in the private repo
`github.com/logchlai/foundation-sites` under `my-site/`.

## Old design conventions

- Bootstrap 5 template. `index.html` links `css/bootstrap.min.css` and `css/style.css`; keep existing classes and the `<!-- Section Start/End -->` comment structure.
- `css/style.css` is the file actually served — edit it, not `scss/`. The `scss/` tree is the template's original source and is not compiled in this repo.
- `index.html` is the primary old home page; `index2.html` and `index3.html` are template variants. Change only the page the user names.
- Photos are in `img/` and vendor scripts in `lib/` (owl carousel, wow, counterup, etc.). Reuse the site's own photography instead of inventing assets. `img/steel.jpg` is the full-resolution original that the new design's hero was derived from.
- Match the surrounding markup (`container`, `display-6 text-uppercase`, bordered pills) so new sections look native.

## Deploy

GitHub Pages publishes this repo from `main`, so the push is the deploy:

```powershell
git add -A
git commit -m "feat: ..."   # semantic prefix
git push origin main
```

Both this repo and the workspace repo are solo-maintained, so committing straight to `main` is the normal workflow; the general feature-branch rule does not apply.

On a fresh machine, configure a git identity and `gh auth login` first (see `../HANDOFF.md`), otherwise the commit fails or the push is rejected. Confirm the publish afterwards:

```powershell
gh api repos/logchlai/logchlai.github.io/pages/builds/latest --jq .status   # built
```

Then fetch the page you changed and check it is actually served.

## Related files

- `../AGENTS.md` — workspace layout, new-design conventions, deploy flow.
- `../HANDOFF.md` — setting up a new machine, preview server, dependency rebuild.
- `../my-site/AGENTS.md` — Hono/Cloudflare rules for the new-design source.
