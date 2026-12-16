<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->

[![Contributors][contributors-shield]][contributors-url]
[![Issues][issues-shield]][issues-url]
[![license][license-shield]][license-url]
[![Website][website-shield]][website-url]
[![Template: Maria by Xoco Themes][template-shield]][template-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://ac.joaoguilhermematos.com/">
    <img src="public/favicon.svg" alt="Azar Cósmico logomark" width="80" height="80">
  </a>

<h3 align="center">Azar Cósmico</h3>

  <p align="center">
    Official website for the Azar Cósmico podcast by João Guilherme Matos — episodes, blog, and videos.
    <br />
    <a href="./CUSTOMIZATION.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://ac.joaoguilhermematos.com/">View Site</a>
    &middot;
    <a href="https://github.com/joaonunovalente/azar-cosmico/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/joaonunovalente/azar-cosmico/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->

## About The Project

[![Azar Cósmico homepage][product-screenshot]](https://ac.joaoguilhermematos.com/)

**Azar Cósmico** is a podcast where João Guilherme Matos blends entertainment and culture, talking with guests in a relaxed, unscripted style. This repository holds the podcast website: the episode archive with an audio player, the blog, YouTube videos, and supporting pages.

The site is static, ships no framework islands, and is built to be fast and accessible:

- Homepage featuring episodes, posts, and ways to listen
- Episodes written in Markdown and validated by content collections, with RedCircle audio
- Paginated episode index (`/episodios/`, `/episodios/pagina/2/`, …)
- Blog (`/blog/`), videos (`/videos/`), listen (`/ouvir/`), and about (`/sobre/`)
- Changelog (`/registo-de-alteracoes/`) driven by `src/config/changelog.ts`
- Privacy and Terms in MDX, a custom 404 page
- Light and dark mode, applied before first paint
- Images optimized through the Astro pipeline, 1200×630 social cards
- Canonical URLs, Open Graph, sitemap, `robots.txt`, and JSON-LD (`PodcastSeries`, episodes, breadcrumbs)

To change copy, content, colors, and typography, see [CUSTOMIZATION.md](./CUSTOMIZATION.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- [![Astro][astro-badge]][astro-url]
- [![Tailwind CSS][tailwind-badge]][tailwind-url]
- [![TypeScript][typescript-badge]][typescript-url]
- [![MDX][mdx-badge]][mdx-url]
- [![Sharp][sharp-badge]][sharp-url]

The project also uses `@astrojs/sitemap`, Prettier, self-hosted Hanken Grotesk and Instrument Serif fonts, and Lucide and Bootstrap Icons.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->

## Getting Started

Follow these steps to get a local copy of the site running.

### Prerequisites

- Node.js `22.12.0` or newer
- npm (the repository uses `package-lock.json`)

```sh
node --version
npm --version
```

### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/joaonunovalente/azar-cosmico.git
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Set the production domain in [`src/config/site.ts`](./src/config/site.ts):
   ```ts
   siteUrl: 'https://ac.joaoguilhermematos.com',
   ```
   Canonical URLs, social images, `robots.txt`, the sitemap, and JSON-LD all derive from this value.
4. Start the development server:
   ```sh
   npm run dev
   ```

The site is served at `http://localhost:4321`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->

## Usage

Available commands (defined in `package.json`):

| Command                 | What it does                                    |
| ----------------------- | ----------------------------------------------- |
| `npm run dev`           | Development server with hot reload              |
| `npm run build`         | Production build to `dist/`                     |
| `npm run preview`       | Serve the production build locally              |
| `npm run check`         | Astro type and content validation               |
| `npm run format`        | Format every file with Prettier                 |
| `npm run format:check`  | Check formatting without changing files         |
| `npm run release:check` | Run `check`, `build`, and `format:check` in one |

Run `npm run release:check` before publishing.

### Content

Each episode is a Markdown file in [`src/content/episodes`](./src/content/episodes) (`ac-*.md`), validated by [`src/content.config.ts`](./src/content.config.ts):

```yaml
---
title: AC 11 - Chat with Pedro Silva
description: Short episode summary.
date: '2020-10-10'
episodeNumber: 11
season: 1
duration: '1:23:45'
audioUrl: https://audio3.redcircle.com/...
image: ''
---
```

- Posts in [`src/content/posts`](./src/content/posts) (`title`, `description`, `date`, `image`)
- Videos in [`src/content/videos`](./src/content/videos) (`title`, `description`, `date`, `youtubeId`, `thumbnail`)
- Listener reviews in [`src/content/reviews`](./src/content/reviews), shown in the homepage carousel

Interface copy lives in [`src/config`](./src/config) (`site.ts`, `home.ts`, `ouvir.ts`, `about.ts`, `changelog.ts`), and colors and spacing are CSS custom properties in [`src/styles/global.css`](./src/styles/global.css).

### Deploy

`npm run build` produces a static site in `dist/` that any static host can serve. On Cloudflare Pages, [`public/_redirects`](./public/_redirects) handles the legacy redirects (`/ac-*` → `/episodios/`) and [`public/_headers`](./public/_headers) sets cache and security headers. The footer shows the `package.json` version and, when the build exposes `CF_PAGES_COMMIT_SHA`, `VERCEL_GIT_COMMIT_SHA`, `GITHUB_SHA`, or `COMMIT_SHA`, the short SHA.

_For more details, see [CUSTOMIZATION.md](./CUSTOMIZATION.md)._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->

## Roadmap

- [x] v2 site with a new design, light and dark themes, and accessibility improvements
- [x] Changelog
- [ ] CMS setup

See the [open issues](https://github.com/joaonunovalente/azar-cosmico/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->

## Contributing

Contributions are welcome. If you have a suggestion, open an issue tagged "enhancement" or send a pull request. The full guide is in [CONTRIBUTING.md](./CONTRIBUTING.md).

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

Before opening a PR, run `npm run release:check` and check keyboard behavior, both color modes, and narrow screens for any interface change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors

<a href="https://github.com/joaonunovalente/azar-cosmico/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=joaonunovalente/azar-cosmico" alt="contrib.rocks image" />
</a>

<!-- LICENSE -->

## License

© João Guilherme Matos. All rights reserved. This project is not distributed under the MIT License. See [LICENSE](./LICENSE), which retains attribution to the Maria theme (© Andrei Alba) and lists the third-party font and icon licenses.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->

## Contact

João Guilherme Matos — [Contact page](https://ac.joaoguilhermematos.com/contact)

Development: [Valente](https://joaonunovalente.com)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->

## Acknowledgments

- [Maria theme](https://xocothemes.com/themes/maria/) by Andrei Alba (Xoco Themes), the starting point for the original design (see [LICENSE](./LICENSE))
- [Astro](https://astro.build/) and [Tailwind CSS](https://tailwindcss.com/)
- [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk) by Alfredo Marco Pradil (SIL Open Font License)
- [Instrument Serif](https://github.com/Instrument/instrument-serif) by Instrument (SIL Open Font License)
- [Lucide](https://lucide.dev/) (ISC License) and [Bootstrap Icons](https://icons.getbootstrap.com/) (MIT License)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->

[contributors-shield]: https://img.shields.io/github/contributors/joaonunovalente/azar-cosmico.svg?style=for-the-badge
[contributors-url]: https://github.com/joaonunovalente/azar-cosmico/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/joaonunovalente/azar-cosmico.svg?style=for-the-badge
[forks-url]: https://github.com/joaonunovalente/azar-cosmico/network/members
[stars-shield]: https://img.shields.io/github/stars/joaonunovalente/azar-cosmico.svg?style=for-the-badge
[stars-url]: https://github.com/joaonunovalente/azar-cosmico/stargazers
[issues-shield]: https://img.shields.io/github/issues/joaonunovalente/azar-cosmico.svg?style=for-the-badge
[issues-url]: https://github.com/joaonunovalente/azar-cosmico/issues
[license-shield]: https://img.shields.io/badge/license-All%20rights%20reserved-000000.svg?style=for-the-badge
[license-url]: ./LICENSE
[website-shield]: https://img.shields.io/badge/-Website-black.svg?style=for-the-badge&logo=googlechrome&logoColor=white
[website-url]: https://ac.joaoguilhermematos.com/
[template-shield]: https://img.shields.io/badge/Template-Maria-0F172A.svg?style=for-the-badge
[template-url]: https://xocothemes.com/themes/maria/
[product-screenshot]: docs/azar-cosmico-theme.png
[astro-badge]: https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro&logoColor=white
[astro-url]: https://astro.build/
[tailwind-badge]: https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white
[tailwind-url]: https://tailwindcss.com/
[typescript-badge]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[typescript-url]: https://www.typescriptlang.org/
[mdx-badge]: https://img.shields.io/badge/MDX-1B1B1F?style=for-the-badge&logo=mdx&logoColor=white
[mdx-url]: https://mdxjs.com/
[sharp-badge]: https://img.shields.io/badge/Sharp-99CC00?style=for-the-badge&logo=sharp&logoColor=white
[sharp-url]: https://sharp.pixelplumbing.com/
