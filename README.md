# Hotspur website

The Hotspur website: guides, docs and the list of spurs, built with
[Jinks](https://hex.pm/packages/jinks). It needs Pooka and Erlang/OTP 29.

```sh
pooka deps download
pooka run -- serve
pooka run -- build
```

The preview runs at http://127.0.0.1:4185 and the built site goes to
`public/`.

- `content/guides/` holds the guides and `content/docs/` the reference
  pages; `order` in their front matter sets their place.
- `data/catalogue.json` is a copy of the
  [spur catalogue](https://github.com/thehotspur/catalogue). The deploy
  workflow fetches the current one before each build.
- `themes/hotspur/` holds the layouts and `static/` the stylesheet and images.

GitHub Actions deploys `main` to GitHub Pages, and again every day so newly
listed spurs appear.

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
