# Foundation Industrial — new design

The redesigned site, staged here so it can be reviewed next to the current one:

- current site — <https://logchlai.github.io/>
- new design — <https://logchlai.github.io/new-design/>

Nothing in this folder is linked from the current site, and nothing outside this
folder was changed. When the new design is signed off, it moves to the root and
this folder disappears.

## These files are generated

`index.html`, `products.html`, `about.html`, `contact.html` and `404.html` are
build output. Editing them by hand works until the next build, then the change is
lost.

The source is a Hono + JSX project (`my-site`, kept outside this repository).
It is prerendered to static HTML:

```sh
cd my-site
npm install
npm run build:static      # writes dist-static/new-design/
```

then copied over this folder. The build refuses to finish if any internal link
points outside `/new-design`, which is what keeps the two sites from colliding.

## Why a subfolder needs a build setting

Every internal link is absolute (`/new-design/products`). That comes from one
constant, `BASE` in `my-site/src/site.ts`; `scripts/build-static.mjs` reads the
matching `PUBLISH_PREFIX`. Moving the site to the root is setting both to `''`
and rebuilding.

## Pages

| File | Page |
|---|---|
| `index.html` | Home — capabilities, process, export markets, site map |
| `products.html` | Six categories of representative parts |
| `about.html` | Company history since 1972 |
| `contact.html` | Enquiry form |
| `404.html` | Not used by GitHub Pages while this folder is not the root |

## Contact form

GitHub Pages cannot process forms, so `contact.html` works in one of two modes,
chosen by the `data-endpoint` attribute on `<form class="contact-form">`:

- `data-endpoint=""` — validates, then opens the visitor's mail client with the
  message filled in.
- `data-endpoint="https://formspree.io/f/xxxx"` — POSTs JSON there and shows an
  inline confirmation.

The enquiry address is set once, in `my-site/src/site.ts` (`EMAIL`). It is
currently a provisional address and must be confirmed before launch.

## Content policy

Every company fact comes from the company's own published history. There is no
certification badge, tolerance figure or lead time anywhere, because the company
has not published one. The product illustrations are representative samples and
are labelled as such on the product page.
