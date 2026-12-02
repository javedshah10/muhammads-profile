# Muhammad — Future in the Making

Personal portfolio website for **Muhammad**, a 13-year-old tech enthusiast learning web development with AI. Built as a single-file project using pure **HTML**, **CSS**, and **vanilla JavaScript** with no external frameworks or build steps required.

## What's Inside

- **Hero (`#top`)** — Interactive particle-lettering canvas (`MUHAMMAD`) with an inline **Edit Text** editor and a clickable scroll cue.
- **About (`#about`)** — Short introduction paired with an interactive particle field (`#gridCanvas`) that responds to pointer and touch movement.
- **My Journey (`#journey`)** — Three 3D-tilt cards highlighting *The Start*, *Learning Web Dev with AI*, and *Future Goals*.
- **Portfolio Photos (`#gallery`)** — Interactive frosted-glass folder lookbook powered by vanilla JS spring physics, showcasing four nature, mountain, and forest photographs with a **Close Photos** button (`Esc` or click to close).
- **Manifesto (`#manifesto`)** — Closing quote and quick navigation back to the top.

## Navigation & Responsiveness

- **Sticky Frosted Navbar** with active section highlighting and a **mobile drawer menu** (`≤ 800px`).
- **Per-Section Next / Previous Buttons** for effortless step-by-step scrolling.
- **Floating Section Dock** at the bottom center for one-click jumping between sections.
- Fluid `clamp()` spacing and sizing tuned for mobile screens, 14-inch laptops, and 24-inch+ desktop monitors, plus `prefers-reduced-motion` support.

## Project Structure

```text
.
├── index.html   # Complete website (HTML, CSS, and vanilla JavaScript)
└── README.md    # Project overview and setup guide
```

## Running Locally

No installation or build step is needed—just open `index.html` in any modern web browser.

## Collaborating with Git

```bash
# Clone the repository
git clone https://github.com/javedshah10/muhammads-profile.git
cd muhammads-profile

# Pull the latest changes
git pull origin main

# After making edits, stage, commit, and push
git add .
git commit -m "Describe your update"
git push origin main
```
