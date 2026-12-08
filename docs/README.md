# WORLDGUARD AI documentation

This directory contains the customer-facing WORLDGUARD AI documentation for GitHub Pages. It is plain HTML/CSS/JavaScript and has no build dependency.

## Local preview

From the repository root:

```bash
python3 -m http.server 8080 --directory docs
```

Open `http://localhost:8080/`.

## Build

No build step is required. The deployable source is the `docs/` directory.

## GitHub Pages

1. Push or merge the repository changes to the `main` branch.
2. Open the GitHub repository **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Select `main` and `/docs`.
5. Save. The site is published by GitHub Pages after the deployment completes.

With the repository name `worldguard-ai`, the proposed public URL is:

`https://saidbennaceur05-cpu.github.io/worldguard-ai/`

## Validation

Check links and local image references with:

```bash
python3 -m http.server 8080 --directory docs
```

Then open each page and use a browser or link checker. The site includes mobile navigation and no external JavaScript or font dependencies.
