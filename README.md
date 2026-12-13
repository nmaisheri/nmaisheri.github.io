# nmaisheri.github.io

Personal portfolio site for Nipun Maisheri, served at https://nmaisheri.github.io.

It is a single-page React app built with Vite and animated with Framer Motion. A second page at `/startupshell` is a longer write-up of selected projects.

## How it works

- Content is kept separate from layout. All text on the main page (profile, projects, experience, skills, nav links) comes from `src/data.js`. The components only render that data.
- `index.html` and `startupshell/index.html` are the two entry points. Vite builds both. Each one sets the light or dark theme before the page renders, so the page doesn't flash the wrong theme.
- `src/App.jsx` renders the Startup Shell page when the path starts with `/startupshell`. Otherwise it renders the main page sections in order: Hero, About, Projects, Experience, Contact.
- Styling uses plain CSS. Colors, fonts and spacing are CSS variables in `src/index.css`, with light and dark values switched by a `data-theme` attribute on `<html>`.
- Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and deploys `dist/` to GitHub Pages.

## Files

```
index.html                Main page entry point
startupshell/index.html   Startup Shell page entry point
vite.config.js            Build config for both entry points
public/                   Static files copied as is (resume.pdf, favicon, preview image)
.github/workflows/        GitHub Pages deploy workflow
src/
  main.jsx                Mounts the React app
  App.jsx                 Chooses the page and orders its sections
  data.js                 All main page content
  index.css               Theme variables and global styles
  icons.jsx               Inline SVG icons
  useTheme.js             Light/dark theme state, saved to localStorage
  components/
    Background.jsx        Animated particle canvas behind the page
    Nav.jsx, Nav.css      Side navigation, theme toggle, scroll progress
    Hero.jsx, Hero.css    Name and intro
    About.jsx             Bio and technical skills
    Projects.jsx          Project cards
    Experience.jsx        Experience timeline
    Contact.jsx           Contact links and resume download
    Footer.jsx            Footer
    Reveal.jsx            Fade-in on scroll wrapper used by the sections
    sections.css          Styles for the main page sections
    StartupShell.jsx/.css Startup Shell page
legacy/                   Previous static version of the site (archived, not built)
```
