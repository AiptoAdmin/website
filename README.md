# aiPTO website

Static site for [www.aiptobio.com](https://www.aiptobio.com), served by GitHub Pages from `main`.

## Styles

The page uses Tailwind CSS v3, compiled to `styles/tailwind.css` (only the classes used in `index.html` and `news/` pages are included).
After adding or changing Tailwind classes in any page, rebuild and commit the CSS:

```sh
npx tailwindcss@3 -i styles/input.css -o styles/tailwind.css --minify
```
