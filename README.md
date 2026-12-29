# FastFree Website

Public GitHub Pages host for the **FastFree Control Center** website:
**https://fastfree.cloud/**

- The Control Center frontend is built from the private source repo
  (`FastFreeCloud/fastfree`, app `apps/fastfree_website`) by
  [`.github/workflows/fastfree_website.yml`](.github/workflows/fastfree_website.yml)
  as a static Flet web app (Pyodide, no server) and deployed to GitHub Pages.
- No application source code lives in this repo — only the Pages workflow
  and repo docs. The private source is checked out read-only during the
  build with `SOURCE_READ_TOKEN`.
- This repo took over the website publisher role from
  `FastFreeCloud/fastfree_releases` (which now hosts builds and releases
  only).

## Re-publish

The site rebuilds on every push to `master` that changes the workflow
file, or manually:

```bash
gh workflow run fastfree_website.yml -R FastFreeCloud/fastfree_website
```
