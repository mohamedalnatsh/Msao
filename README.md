# Msao | Multi-Section Landing Template

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

A long-form landing page template with articles, gallery, features, services, work steps, events, team, testimonials, pricing, statistics, videos and a contact section.

**[Open the live demo](https://mohamedalnatsh.github.io/Msao/)**

---

## Overview

Msao is a template for a site that needs many sections on one page. Every block has its own anchor and styling, so you can keep the sections you need and delete the rest. `JS/main.js` adds the animated statistics counters and the countdown timer.

## Features

- **Thirteen sections**, articles, gallery, features, services, work steps, events, team, testimonials, pricing, skills, videos, statistics and a discount banner.
- **Animated counters** in `JS/main.js` (`startCount()`) for the statistics strip.
- **Countdown timer** wired to a fixed target date; change the date in `JS/main.js` before using it.
- **Cairo webfont** for Arabic typography, Font Awesome icons and `normalize.css` for consistent rendering.
- **Responsive layout** with a sticky header and smooth in-page anchors.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 (`normalize.css` + `Msao.css`) |
| Logic | Vanilla JavaScript (`JS/main.js`) |
| Fonts and icons | Cairo, Font Awesome |
| Hosting | GitHub Pages |

## Getting Started

No build step and no dependencies. Clone the repository:

```bash
git clone https://github.com/mohamedalnatsh/Msao.git
cd Msao
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Customization

- **Colours and layout** live in `css/Msao.css`; the icon font is `css/all.min.css`.
- **Sections**: every block is a `<section>` in `index.html` with its own anchor in the header menu. Delete what you do not need and drop the matching menu link.
- **Images**: replace the files in `images/`, keeping the names the markup expects.
- **Countdown**: set `countDownDate` in `JS/main.js` to your own date.
- **Counters**: the numbers in the statistics strip are animated by `startCount()`.

## Troubleshooting

**Icons show as empty squares.** `css/all.min.css` is missing or the path is wrong. As a fallback, link Font Awesome from a CDN.

**Cairo does not render.** If the local `webfonts/` are missing, link the font from Google Fonts instead.

**The countdown shows zeros.** The target date in `JS/main.js` is in the past; set a new one.

## Project Structure

```text
Msao/
├── index.html      # all page sections
├── css/
│   ├── Msao.css
│   ├── normalize.css
│   └── all.min.css # icon font
├── JS/
│   └── main.js     # counters and countdown
├── images/         # articles, gallery, team avatars
└── webfonts/
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
