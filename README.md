<p align="center">
  <img src="docs/assets/header.svg" alt="derHirte: one hour of techno every week" width="100%">
</p>

<p align="center"><b>One hour of techno every week.</b></p>

The central repository for **derHirte**, a personal techno project and brand (deep and hypnotic techno). It holds the official website and the material behind it.

**derHirte** is German for "the shepherd". The project explores underground techno and joins two passions: web design and programming, and club culture with its weekly sessions, the *WeekCasts*.

---

## Getting started

The site is static, with no build step and no dependencies. Clone the repository and serve the `web/` folder, or open `web/index.html` directly in a browser.

```powershell
git clone https://github.com/joseantoniopastorrivera-dev/derHirte-project.git
cd derHirte-project
python -m http.server 8000 --directory web
```

Then open `http://localhost:8000`.

---

## Repository layout

| Path | Contents |
| --- | --- |
| `web/index.html` | The single page: markup and the inline script for the players and countdowns |
| `web/style.css` | Dark theme with custom properties, Grid and Flexbox layout, and 3D card flips |
| `web/*.png` | *WeekCast* cover art, merchandise photos and channel background |
| `docs/assets/header.svg` | README header image |
| `.github/` | Markdown lint workflow, issue templates and pull request template |

---

## Website

One page, written in Spanish, that a fixed navigation bar splits into these sections:

```text
+------+   +-------------+   +-----------+   +---------+
| Hero |-->|  Live set   |-->| WeekCasts |-->|  Merch  |
+------+   +-------------+   +-----------+   +---------+
                                                  |
                         +---------+   +-------+  |
                         | Contact |<--| About |<-+
                         +---------+   +-------+
```

| Section | Contents | Key idea |
| --- | --- | --- |
| Hero | Project title and call to action | One click leads to the sessions |
| Live set | Featured *WeekCast 15* with a release countdown | A `data-release` date drives the timer |
| WeekCasts | Embedded YouTube player and a grid of session cards | Released cards load their video; upcoming cards flip and count down |
| Merch | T-shirts, hoodie and slipmat with prices | Showcase only: every buy button reads "coming soon" |
| About | The project's philosophy | Short manifesto of the brand |
| Contact | Booking and contact form | Formspree receives the form, so the site needs no backend |

| Technology | Use |
| --- | --- |
| HTML5 | Semantic page structure |
| CSS3 | Custom properties, Flexbox, Grid, responsive layout and 3D effects |
| JavaScript | Live countdown timers and the YouTube player switch, with no framework |
| Formspree | Booking and contact form |

The site runs locally only: GitHub Pages and other deployments are off.

---

## Quality checks

The `Markdown lint` workflow runs `markdownlint-cli2` on every Markdown file for each pull request and each push to `main`. Run the same check locally:

```powershell
npx markdownlint-cli2 "**/*.md"
```

---

## Links

| Platform | Profile |
| --- | --- |
| YouTube | [@derHirteMusic](https://www.youtube.com/@derHirteMusic) |
| SoundCloud | [derHirte on SoundCloud](https://on.soundcloud.com/kuNJIgo6ykCbDVeou8) |
| Instagram | [@derhirtemusic](https://www.instagram.com/derhirtemusic) |
| TikTok | [@derhirtemusic](https://www.tiktok.com/@derhirtemusic) |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |

---

&copy; 2026 derHirte. All rights reserved.
