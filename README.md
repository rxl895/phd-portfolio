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

This is the PhD-era portfolio. The MS-era academic site lives at the separate `rxl895.github.io` repo (custom domain: `ritikalamba.site`) — that one is untouched.

To serve this one on GitHub Pages: in repo settings → Pages, set source to `main` branch, root (`/`). It will be served at:
**https://rxl895.github.io/phd-portfolio/** (and via custom-domain CNAME, **https://ritikalamba.site/phd-portfolio/**)
