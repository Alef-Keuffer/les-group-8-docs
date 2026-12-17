# LES group 8 docs site

The documentation site of [MESW-LES-2627/les-project-group-8](https://github.com/MESW-LES-2627/les-project-group-8),
built outside that repo. Published at https://alef-keuffer.github.io/les-group-8-docs/ — one version per ref:
`staging/` and each `iter-N/` tag.

The group repo is only read, never written. `.github/workflows/publish.yml` runs daily, on a push to `main`, and on
demand (`gh workflow run publish.yml`). For each ref it checks out the group repo, lays `site/`, `scripts/` and
`frontend/src/tokens.css` over the checkout, generates the views and builds the site.

## Secret

`PROJECT_TOKEN`: a classic personal access token with the `read:project` scope. It reads the iteration boards and the
group's CI artifacts. Without it the board pages and the iteration backlog show gaps.

## Build locally

```sh
# in a checkout of the group repo, with this repo's site/, scripts/ and frontend/src/tokens.css copied over it
cd site && pnpm install && SITE_REF=staging pnpm dev
```
