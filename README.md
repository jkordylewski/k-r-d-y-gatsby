# kordynet.com

The source for [kordynet.com](https://www.kordynet.com), the personal website of
Les Kordylewski: his biography, publications, articles and personal writing, in English
and Polish.

I built and maintain the site.

## What's on the site

- **Biography** in English and Polish
- **Publications**, plus pages on his scientific work, including gap junctions and forensics
- **Book pages** with covers and artwork
- **Family history and astronomy**, including pages on Kazimierz Kordylewski and
  Tadeusz Banachiewicz, and on Sputnik
- **Esperanto** pages and a curated set of links
- PDFs and scanned material in `static/`

## How it's built

- [Gatsby](https://www.gatsbyjs.com/) 4 and React, with Markdown and MDX content
- Images handled by `gatsby-plugin-image` and `gatsby-plugin-sharp`
- Custom CSS with a responsive layout and a tap-to-open mobile menu
- SEO through React Helmet, canonical URLs and a web app manifest
- Deployed on Netlify. The redirects (`.html` URLs to clean URLs, plus HTTPS and `www`)
  are set up in `gatsby-config.js`.

```
src/
  components/   layout, header, menu, SEO, and link lists for each section
  images/       portraits, book covers and figures
  pages/        one page per section (bio, publications, book, gap junction, etc.)
static/         PDFs and supporting files, served as-is
```

## Running it locally

```bash
yarn install
yarn develop     # http://localhost:8000
yarn build       # production build in public/
yarn serve       # preview the production build
```
