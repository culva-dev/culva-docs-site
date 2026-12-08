# Culva Documentation Site (docs.culva.dev)

> Hosts in this repository still read `culva.dev` (api, app, docs): they are
> the live deployment. They move to `culva.dev` once its DNS is delegated.


Static documentation builder: Markdown content + a shared page shell, rendered
to `dist/` by `build.py`. No JS framework.

## Layout

- `content/*.md` — the documentation pages (front-matter `title`)
- `templates/page.html` + `assets/site.css` / `site.js` — page shell
- `assets/logo/` — brand images copied into `dist/assets/` at build time
- `build.py` — renders every `content/*.md` page into `dist/`

## Writing

Every page follows `WRITING_RULES.md`: one mode per page, an outcome
sentence first, verb headings, code next to its step, `## Verify`, `## Next`.
Read it before adding a page.

## Build

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python build.py      # outputs dist/
.venv/bin/python verify_build.py
```

The build fails when the page inventory and navigation differ or when required
page metadata is missing. Verification checks unique metadata, self-canonicals,
JSON-LD, the XML sitemap, text machine files, and the custom 404 document.

Deploy target: Cloudflare Pages project `spmos-docs` (custom domain
`docs.culva.dev`), production branch `main`.

Public product language is English-only. Operational hostnames, credentials,
private network details, rollback paths, and internal-only benchmark artifacts
belong in the private handover, not in this public repository.
