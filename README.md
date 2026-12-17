# Guru Shabadi’s website

A dependency-free static website built with HTML and CSS.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publishing

GitHub Pages can serve the site directly without a build step.

Make changes on the default branch, `source`. When publishing, fast-forward `master` to the same commit so both branches stay in sync. Verify that both remote branches point to the same commit, then check the [live site](https://guru.prerana.io/) for the update.
