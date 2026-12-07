# aiPTO website

Static site for [www.aiptobio.com](https://www.aiptobio.com), served by GitHub Pages from `main`.

## Styles

The page uses Tailwind CSS v3, compiled to `styles/tailwind.css` (only the classes used in `index.html` and `news/` pages are included).
After adding or changing Tailwind classes in any page, rebuild and commit the CSS:

```sh
npx tailwindcss@3 -i styles/input.css -o styles/tailwind.css --minify
```

## News

`news/index.html` lists all news items, newest first. The homepage `#news` section shows only the latest 3.
To add an item, add its card at the top of `news/index.html` and of the homepage grid, and drop the homepage's oldest card.
Each card carries a category tag: Press release, Publication, Media or Team. Full press releases get their own page in `news/`.
