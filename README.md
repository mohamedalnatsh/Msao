# Msao

Project Overview
- **Project name**: `Msao` — a static personal/portfolio website built with HTML and CSS.
- **Purpose**: A template-style personal website to showcase articles, a gallery, features, team members, services, and other sections. The project consists of HTML, CSS, images, and optional web fonts.

Repository Structure
- `index.Html`: The main homepage.
- `css/`: Stylesheets
  - `normalize.css` — browser reset/normalization.
  - `Msao.css` — main project styles.
  - `all.min.css` — bundled icon/font CSS (e.g., Font Awesome).
- `JS/`: Contains `main.js` for simple JavaScript behavior.
- `images/`: Project images (articles, gallery, avatars, etc.)
- `webfonts/`: Web fonts (if included locally).

Requirements
- A modern browser (Chrome, Edge, Firefox) with HTML5 and CSS3 support.
- No server required — the project is static and can be opened directly.

Running Locally
- Open the project folder and double-click `index.Html`, or run from PowerShell:

```powershell
start .\index.Html
```

- To serve the site locally (useful during development):

```powershell
# If you use VS Code Live Server: open the folder and click "Go Live"
# Or using Python 3's simple HTTP server (serves current folder):
python -m http.server 8000; start http://localhost:8000/index.Html
```

Fonts and Icons
- The project loads the Google font `Cairo` via link in `index.Html`.
- Font Awesome (or other icon sets) is included via `css/all.min.css`. If icons do not show, replace with the CDN link.

Customization and Development Tips
- Edit `css/Msao.css` to change colors, layout, and typography.
- Optimize images (WebP or compressed JPEG/PNG) before publishing.
- Minify CSS and JavaScript for production builds and remove unused rules.
- If deploying to a Linux/Unix host, ensure file names and paths match case-sensitively.

Common Issues & Fixes
- Font Awesome icons missing: ensure `css/all.min.css` exists, or use CDN:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" />
```

- Google fonts not loading: check internet access or host fonts locally in `webfonts/` and update the `@font-face` or link paths.

License & Credits
- This project is a personal template. Add a `LICENSE` file (e.g., MIT) if you want to make the license explicit.
- Fonts: Google Fonts (Cairo). Icons: Font Awesome (if used).

Contact
- Author: Msao
- For help or contributions, add contact details or open an issue in the project repository.

Suggested Next Steps (optional)
- Add a `LICENSE` file (e.g., MIT) and a `CONTRIBUTING.md` to accept contributions.
- Add a `favicon.ico` and improve SEO meta tags in `index.Html`.
- Replace local icon CSS with CDN links if `all.min.css` is not present.

If you want, I can also:
- translate this README into other languages;
- add a `LICENSE` (MIT) and `CONTRIBUTING.md`;
- modify `index.Html` to use CDN for Font Awesome.
