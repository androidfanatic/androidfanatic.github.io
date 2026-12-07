# AGENTS.md

Personal site served by GitHub Pages at https://manishraj.dev (`CNAME`). Branch `master` is what's live: every push publishes.

## Layout

| Path | What it is |
|---|---|
| `index.code.html` | Source of the landing page. Edit this. |
| `index.html` | Minified build of `index.code.html`. Never edit by hand. |
| `publish_index.sh` | Minifies `index.code.html` → `index.html`, commits both, pushes. |
| `blog/hugo/` | Hugo source for the blog: `content/post/*.md`, `config.toml`, `static/`, `themes/blog-theme/` (vendored, edit freely). |
| `blog/` (everything except `hugo/`) | Generated blog output, committed. Never edit by hand. |
| `blog/publish.sh` | Runs `hugo` (output goes to `blog/` via `publishDir = ".."`), commits everything under `blog/`, pushes. |

## Blog: run locally

Needs Hugo ≥ 0.171 (`brew install hugo`). The theme was patched for current Hugo; older versions may not build it.

From `blog/hugo/`:

```bash
hugo server -D --renderToMemory --disableFastRender \
  --baseURL http://localhost:1313/blog/ --appendPort=false
```

Then open http://localhost:1313/blog/.

- **Always pass `--renderToMemory`.** Without it the dev server writes localhost URLs into the committed `blog/` output. If that happens: `git checkout -- blog ':!blog/hugo'`.
- `--disableFastRender`: fast render serves stale pages after template edits.
- `--baseURL` override: `config.toml` sets `baseurl = "https://manishraj.dev/blog/"` with `canonifyurls = true`, so without it every link and the CSS point at the live site.
- The "Home" menu link points at https://manishraj.dev/ on purpose.

## Blog: new post

```bash
cd blog/hugo && hugo new post/my-slug.md   # created with draft: true
```

Set `draft: false` to publish. Raw HTML is allowed in Markdown (`markup.goldmark.renderer.unsafe = true`). Images go in `blog/hugo/static/img/` and are referenced as `/img/...`.

## Publishing

Both scripts commit and push straight to `master`, which makes the change live. Only run them when the user asks to publish.

- Blog: `cd blog && ./publish.sh` (builds with the production baseURL; don't pass `--baseURL`).
- Landing page: `./publish_index.sh` from the repo root.

Before publishing, check `git status`: `blog/publish.sh` runs `git add .` under `blog/`, so anything stray there ships too.

## Git

- Remote is SSH: `git@github.com:androidfanatic/androidfanatic.github.io.git`.
- The repo is public: never commit secrets or tokens.
- `.gitignore` excludes `.hugo_build.lock`, a file Hugo creates while running.
