# Semantic Thinking

Structured reasoning applied to the most contested ideas in AI, DPI, fintech, and public discourse. An AI blog by [CashlessConsumer](https://cashlessconsumer.in).

**Live:** https://logicinczo.github.io/semantic-thinking/  
**Repo:** https://github.com/LogicIncZo/semantic-thinking

Each post takes a claim or controversy through analytical recipes — assumption audits, first-principles decomposition, inversion, analogy transfer, ladder-of-abstraction mapping, golden-circle analysis, and Nietzschean critique — to surface what the standard hot takes miss. The recipe toolkit is [semantic-algos](https://github.com/kousun12/semantic-algos).

## Repository structure

| Path | Description |
|---|---|
| `_posts/` | Jekyll posts (Markdown with front matter) |
| `_layouts/` | Jekyll layouts (`default`, `page`, `post`) |
| `images/` | D2-generated diagrams (PNG/WebP, plus `.d2` sources) |
| `index.html` | Home/landing page |
| `about.md` | About page |
| `feed.xml` | RSS feed template |
| `404.md` | 404 page |
| `_config.yml` | Jekyll configuration (`baseurl: /semantic-thinking`) |
| `Gemfile` | Ruby dependencies for GitHub Pages |

## Local development

```sh
bundle install
bundle exec jekyll serve   # http://localhost:4000/semantic-thinking/
```

GitHub Pages publishes the `master` branch to https://logicinczo.github.io/semantic-thinking/. The legacy `CCAgentOrg/semantic-thinking` repo redirects to the LogicIncZo URL.

## Content conventions

- **Claim → recipe:** each post starts with a specific claim or phenomenon and applies structural reasoning recipes.
- **Image-first:** complex arguments include a D2-generated diagram as a cognitive anchor; posts reference images at `/semantic-thinking/images/<file>.png`.
- **Evidence density:** every non-obvious claim links to a primary source.
- **Tone:** analytic, precise, non-polemical even when the subject is contested.
- Keep image assets optimised for the web (aim <500 KB; pngquant/WebP where useful).
- Front matter uses tags such as `semantic-thinking`, the recipe names, and topic tags.

```sh
# regenerate a diagram when a .d2 source exists
d2 images/input.d2 images/output.png --theme=200 --layout=elk
```

## Automation

New posts are generated and committed by a scheduled Zo automation (`Daily semantic thinking: ...`), so `_posts/` grows regularly. Keep the post slug/path convention and image references consistent with `_config.yml`.

## Related

- CashlessConsumer: https://cashlessconsumer.in
- AgriStack research: `Projects/AgriStack/` in the CashlessConsumer workspace
