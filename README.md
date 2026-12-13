<p align="center">
  <img src="./favicon.svg" width="72" height="72" alt="">
</p>

<h1 align="center">ProHomeLab for Astro</h1>

<p align="center">
  <strong>English</strong> · <a href="./README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://theme.prohomelab.com/">Documentation</a> ·
  <a href="https://theme.prohomelab.com/gallery/">Gallery</a> ·
  <a href="https://theme.prohomelab.com/downloads/astro-theme-prohomelab-0.0.1.tgz">Download 0.0.1</a> ·
  <a href="https://github.com/stilicho2011/prohomelab-theme-docs/issues">GitHub Issues</a>
</p>

I built **ProHomeLab** for [my homelab blog](https://prohomelab.com/en/). I write in Obsidian, so I wanted to keep each article, its screenshots and its translation in one folder. The theme turns those Markdown files into a static Astro site with search, RSS feeds and a language switcher.

**Version 0.0.1 is ready for testing.** This repository hosts the documentation and the installable theme archive. You can [try it locally](https://theme.prohomelab.com/getting-started/) without cloning the repository or setting up hosting.

## A look at Lab Notes

I used a sample blog called *Lab Notes* to show how the same content looks in both color schemes. Open a screenshot to see it at full size.

| Homepage in light mode | Homepage in dark mode |
| :---: | :---: |
| ![Lab Notes homepage with a server rack illustration and the latest post](./examples/en-home-light.webp) | ![Dark version of the Lab Notes homepage](./examples/en-home-dark.webp) |

### One post, two screen sizes

On a desktop, the table of contents sits alongside the article. On a phone, readers can expand it above the text. The example below is a walkthrough of a backup restore.

<p align="center">
  <img src="./examples/en-article-light.webp" width="75%" alt="Desktop article with a table of contents, a tip and Docker and Podman tabs">
  <img src="./examples/en-phone-dark.webp" width="22%" alt="The same post on a phone with a collapsible table of contents">
</p>

- **[Write in Obsidian](https://theme.prohomelab.com/obsidian/)** and keep wiki links, embedded images and callouts in your Markdown.
- **[Document a setup](https://theme.prohomelab.com/gallery/)** with command tabs, Mermaid diagrams, charts and step-by-step instructions. The gallery includes the Markdown behind each example.
- **[Publish translations](https://theme.prohomelab.com/i18n/)** alongside the original post. Readers can switch to a translation directly from the article.
- **[Customize the theme](https://theme.prohomelab.com/configuration/)** or [replace individual components](https://theme.prohomelab.com/component-overrides/). The [recipes](https://theme.prohomelab.com/recipes/) explain how I added news and tools to my own site.

## Try it locally

The examples use Astro 7.4.12, which requires Node.js 22.23.4 or newer. The build was tested with Node.js 24.20.0 and npm. A spare VM is a good place to try the preview.

1. Create a folder called `my-blog`.
2. [Download the theme archive](https://theme.prohomelab.com/downloads/astro-theme-prohomelab-0.0.1.tgz) into that folder. Keep it intact. You can check the file against the [SHA-256 checksum](https://theme.prohomelab.com/downloads/astro-theme-prohomelab-0.0.1.tgz.sha256).
3. Open a terminal in `my-blog` and run the following commands.

```sh
npm init -y
npm pkg set type=module scripts.dev="astro dev" scripts.build="astro build" scripts.preview="astro preview"
npm install astro@7.4.12
npm install ./astro-theme-prohomelab-0.0.1.tgz
```

Next, follow **[Your first blog](https://theme.prohomelab.com/first-blog/)** to configure Astro, define the content collections and add the homepage and first post. The archive contains the theme itself. The guide provides the four files for your new blog.

Run `npm run dev` and open the URL printed in your terminal. Look for your post at `/posts/my-first-post/`. To test Pagefind search, stop the dev server and preview the built site.

```sh
npm run build
npm run preview
```

Already have an Astro 7.4.x site? Follow the [installation instructions for an existing project](https://theme.prohomelab.com/getting-started/#installing-in-an-existing-project). Keep the archive next to `package.json` so `npm ci` can install it on the next build.

## Help me test the theme

Can you turn one of your own notes into a post using just the guide? If a step is missing or something breaks, [open a GitHub issue](https://github.com/stilicho2011/prohomelab-theme-docs/issues/new). Include the page and step, what you expected and what happened. For installation problems, add your OS, the output of `node --version` and `npm --version`, and the first error message. Remove any credentials or private details before posting.

## License

The ProHomeLab theme is released under the MIT license. The archive includes the full text in `LICENSE`.
