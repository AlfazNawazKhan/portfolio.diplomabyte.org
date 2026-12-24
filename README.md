# DiplomaByte Landing Page

**Study Smart, not just hard.**

The landing page for [DiplomaByte](https://diplomabyte.vercel.app), an AI-powered edtech platform for Bangladeshi Diploma in Engineering (CST) students, built around Google NotebookLM notebooks aligned to the 2022 BTEB syllabus.

## Features

- Full-screen hero with a looping, fading background video
- **CSE Mode** toggle, remembered in the browser with `localStorage`
- Overview of platform contents: NotebookLM notebooks, video lessons, audio podcasts, chapter discussions, infographics, flashcards, quizzes and mindmaps
- Scrolling topic marquee
- English and Bangla text
- Links to the main platform and a [feedback form](https://forms.gle/sf3hpQVvmB2iJHTY8)

## Tech stack

The page is plain **HTML, CSS and JavaScript**, with fonts from Google Fonts and Fontshare. It needs no build step.

## Getting started

```bash
git clone https://github.com/AlfazNawazKhan/portfolio.diplomabyte.org.git
cd portfolio.diplomabyte.org
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Project structure

```
.
├── index.html               # Page markup
├── styles.css               # Styles, including CSE Mode
├── script.js                # Video fade, marquee, CSE Mode toggle
├── assets/                  # Logo
├── src/                     # React prototype (not used by the live page)
├── vercel.json              # Vercel config (static, no build)
└── .github/workflows/       # GitHub Pages deployment
```

## Deployment

- **GitHub Pages:** every push to `main` deploys the repository through GitHub Actions.
- **Vercel:** import the repository. `vercel.json` serves the root folder as a static site.

## Author

**Md. Alfaz Nawaz Khan Shrabon**, founder of DiplomaByte
[GitHub](https://github.com/AlfazNawazKhan)
