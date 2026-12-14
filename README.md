# Prescience Lab website

Source for http://presciencelab.org/, built by GitHub Pages with Jekyll.

## Layout

- `index.md`: the home page.
- `_layouts/default.html`: the page frame (logo header, favicon, width).
- `_layouts/post.html`: the frame for posts.
- `_posts/`: posts, named `YYYY-MM-DD-title.md`.
- Other `.html` files and the project folders (`Virtuoso/`, `Clairvoyance/`, ...) are archive pages. They have no front matter, so Jekyll copies them without changes.

## Write a post

Make `_posts/2027-01-15-my-title.md`:

```markdown
---
title: My Title
---

Text in Markdown.
```

The post is served at `/posts/2027/01/15/my-title/`.

## Preview locally

```sh
nix shell nixpkgs#ruby_3_3
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/.
