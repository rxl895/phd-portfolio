# Ritika Lamba — Personal Portfolio

Single-file academic portfolio for Ritika Lamba (PhD student, Computer Science & Engineering, Case Western Reserve University).

Built as one self-contained `index.html` — no build step, no framework. Hosted on GitHub Pages.

## Sections

- **Home** — research focus and quick links
- **Publications** — selected papers (SPOKE, SHAPE, Diffusion Reasoning for Formal Logic)
- **Demos** — interactive in-browser demos (Plutchik wheel projection · noise-to-conclusion diffusion)
- **News** — recent papers, milestones, submissions
- **CV** — academic and industry experience
- **Contact** — get in touch

## Local preview

```bash
cd rritika-portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)

The repo is named `rxl895.github.io`, so GitHub Pages serves `index.html` automatically at:
**https://rxl895.github.io/**

In repo settings → Pages, ensure the source is `main` branch, root (`/`).
