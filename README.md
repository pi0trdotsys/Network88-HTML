<div align="center">

<img src="images/wifi_icon_rounded.png" width="96" alt="">

# Network88 website

**The website of Network88, an Android app that checks the speed of your internet connection.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/Network88-HTML/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Network88-HTML/actions/workflows/ci.yml)
![HTML, CSS, JavaScript](https://img.shields.io/badge/HTML_·_CSS_·_JavaScript-no_build_step-E34F26?logo=html5&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/Network88-HTML)](LICENSE)

[**The Network88 app**](https://github.com/pi0trdotsys/Network88-Android) · [Report a problem](https://github.com/pi0trdotsys/Network88-HTML/issues)

</div>

Five plain pages that show what [Network88](https://github.com/pi0trdotsys/Network88-Android) can do, which versions came out and
how to get in touch. They are written by hand in HTML, CSS and JavaScript, without a framework or a build step, so you can open them
straight from the folder. The site is in English.

## Screenshots

| Home page | Features | Releases |
|:---:|:---:|:---:|
| <img src="docs/screenshots/index.png" width="270" alt="Home page with the Network88 icon, a clock at the top and the menu"> | <img src="docs/screenshots/features.png" width="270" alt="Features page with the menu bar and a list of what the app can measure"> | <img src="docs/screenshots/releases.png" width="270" alt="Releases page with a table of versions, dates and changes"> |

## Features

- **Five pages**: the home page, the features of the app, its releases, information about the project and contact details.
- **A clock**: the home page shows the current time and date and updates them every second.
- **A moving icon**: the Wi-Fi sign on the home page changes in a loop, like a signal that comes and goes.
- **A video of the app**: the features page plays a short preview from YouTube.
- **Nothing to build**: every page is a plain file that opens in any browser.

## Getting started

### Install

```bash
git clone https://github.com/pi0trdotsys/Network88-HTML.git
```

Open `index.html` in a browser. That is all.

## Privacy

The site has no analytics and sets no cookies of its own. It loads its fonts from Google Fonts, and the features page embeds a
YouTube video, so your browser connects to both.

## Tech stack

- **Pages**: HTML, CSS and plain JavaScript
- **Fonts**: Roboto Mono, VT323 and Material Symbols from Google Fonts

## Development

- `index.html`, `features.html`, `releases.html`, `about-us.html`, `contact.html`: the pages
- `css/network88.css`: the look of all pages
- `js/Date.js`, `js/SwapIcon.js`: the clock and the moving icon
- `images/`: app icons and the logos of GitHub and the app stores

CI checks that the links between the files work and that the scripts have no syntax errors.

## Project status

Stable. Changes are rare. Known limits:

- The releases page ends at version 0.2.1. Newer versions are in the [app's repository](https://github.com/pi0trdotsys/Network88-Android/releases).
- The form on the contact page does not send messages. Use the e-mail address above it.
- The old address of the site, `network88.000.pe`, no longer shows it.

## License

MIT, see [LICENSE](LICENSE).
