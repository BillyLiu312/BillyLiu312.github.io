# BillyLiu312.github.io

Personal academic homepage of **Mengfan Liu** — Ph.D. student at SJTU IRMV Lab,
working on humanoid loco-manipulation and force-aware whole-body control.

Live at: <https://billyliu312.github.io>

## Stack

Plain HTML + CSS, one small inline script for the light/dark toggle.
No build step, no dependencies, no Jekyll (`.nojekyll` is present).

```
index.html    all content
style.css     all styling (colours and spacing live in :root)
```

## Editing

Almost everything you want to change is in `index.html`:

| What | Where |
| --- | --- |
| Name, tagline, affiliation | `#top` section |
| Research interests | `#research` |
| Publications + BibTeX | `#publications` |
| Project cards | `#projects` — each `<a class="card project">` |
| Contact links | `#contact` |

Colors: edit the CSS variables at the top of `style.css`
(`--bg`, `--ink`, `--accent`, ... there is a separate block for dark mode).

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Pushing to `main` is enough — GitHub Pages serves the repo root directly
(Settings → Pages → Deploy from a branch → `main` / `/ (root)`).

## TODO

- [x] Email in `#contact` — shown as `mengfan_liu [at] sjtu.edu.cn`; the `mailto:` href
      is assembled by the inline script from the base64 `data-mail` attribute, so no
      plaintext address ships in the HTML.
- [ ] Add a profile photo or figure if you want one.
- [ ] Keep the publications list in sync with Google Scholar.
