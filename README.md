# bkurmanbek.github.io

Bakytzhan Kurmanbek's personal blog on AI, machine learning and maths, built with [Quarto](https://quarto.org) and published to GitHub
Pages by `.github/workflows/publish.yml`.

```bash
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
export QUARTO_PYTHON=$PWD/.venv/bin/python
quarto preview        # write
quarto render         # runs the posts' code and updates _freeze/ (commit it)
git push              # the Action renders from _freeze/ and publishes to gh-pages
```

Papers: edit only `papers.yml` (in the order shown; `$...$` is maths; `selected: true` also lists a paper on Home).
The citation, links and BibTeX are generated from it. Your photo: replace `images/profile.webp` and `images/profile.png`
(square, 400 × 400 px, same names). The sharing card is `images/og-card.png` (1200 × 630). The sidebar is
`theme/sidebar.html`; the colours, light and dark, are at the top of `styles.css`. New post: copy a folder in `posts/`,
keep `draft: true` until it's ready; the Writing list on Home appears with the first published post. Fonts: Inter and
JetBrains Mono (SIL Open Font License, in `fonts/`).
