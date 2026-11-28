# Amen Chemengui — Portfolio

My personal portfolio: a Neovim-inspired developer site with an animated
code-wall intro and an interactive terminal-style editor — projects, skills,
certificates and links, all in one place.

- **Live on Vercel:** https://amen-portfolio-v2.vercel.app/
- **Live on GitHub Pages:** https://amen0033.github.io/amen-chemegui/

Built from [Koussay Mehdouani's dev-portfolio-template](https://github.com/amkkoussay/dev-portfolio-template)
(MIT), personalized with my own projects, certificates and links. All data
lives in a single file, `portfolio.config.json`.

## Preview locally

```sh
python3 serve.py
```

Open `http://localhost:8767/` (intro) and `http://localhost:8767/site/`
(editor).

## Regenerate the site data

```sh
# Uses the unauthenticated GitHub REST API — no token needed
node scripts/build-data.mjs --fetch-public=amen0033
```

This refreshes GitHub stats, the contribution window and the code wall
(built from my real repositories).

## Deploy

Static site, no build step. Deploy the repository root directly to
**Vercel** or **GitHub Pages** (Settings → Pages → Deploy from branch
`main`, folder `/`).

## License

MIT. Template © Koussay Mehdouani; content © Amen Chemengui.
