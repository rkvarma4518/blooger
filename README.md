# Blooger

A responsive blog homepage template built with plain HTML and CSS. No build step and no framework.

## Features

- Responsive layout with a mobile hamburger menu (pure CSS)
- Featured posts, "New Posts" list, categories, popular posts and popular tags
- Footer with about text, newsletter form and social icons
- Poppins font via Google Fonts, icons via Font Awesome (both loaded from a CDN)

## Project structure

```
index.html     the page
css/style.css  styles
js/main.js     small script (scroll to top)
images/        post and banner images
icon/          social and arrow SVG icons
```

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish on GitHub Pages

Repo **Settings → Pages → Deploy from a branch → `main` / root**. The site goes live at
`https://<your-username>.github.io/<repo-name>/`.

## Customize

- Replace the placeholder titles, text and images in `index.html` and `images/`.
- Colors and fonts are set at the top of `css/style.css` (`:root` variables).
- Menu links are `#` placeholders. Point them to your own pages.

## Known issues

- The newsletter form is only a front-end form and doesn't send anywhere yet.
- `js/main.js` uses jQuery, which the page doesn't load, so scroll-to-top doesn't animate. Add a jQuery `<script>` tag
  before `main.js`, or replace it with plain JavaScript. The search code in the same file has no matching form on the page.

## License

Add a license of your choice (for example MIT).
