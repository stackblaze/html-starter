# HTML starter

A plain HTML and CSS static site, ready to deploy on [StackBlaze](https://www.stackblaze.com).
No build step: the files are served as they are.

```
public/index.html     the home page
public/styles.css     the styles
public/404.html       shown for a page that does not exist
public/confetti.js   the confetti on the home page
```

## Run it locally

Open `public/index.html` in a browser, or serve the folder:

```sh
npx serve public
```

## Make it yours

1. Click **Use this template** on GitHub to get your own copy of this repo.
2. Edit the pages and add your own.
3. In StackBlaze, create a **static site** from your repository. The output directory is `public`. Every push redeploys it.

## The confetti

The page throws confetti when it opens and wherever you click, unless the visitor prefers reduced
motion. To remove them, delete `public/confetti.js` and the `<script>` tag that loads it.

## License

MIT
