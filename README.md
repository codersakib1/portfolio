# Md Sheybul Alif Sakib — Portfolio

Personal portfolio of **Md Sheybul Alif Sakib** (*a.k.a. Pirate of the Volts* ⚡): EEE undergraduate at Sonargaon University, cybersecurity enthusiast and programmer.

**Live site:** https://codersakib1.github.io/portfolio/

## Highlights

- Boot-screen intro, a live terminal that types `whoami`-style commands, and a "Learn • Hack • Defend • Innovate" motto
- Photo frame with an ID-scan effect, floating skill chips and 3D tilt
- Skills shown as a circuit board: click a module to route the signal and filter skills
- Projects with links to code and live demos
- Certificates gallery with a full-screen lightbox
- Education timeline and a photo reel with a scan-line slide transition
- **Knowledge Vault** — two tracks:
  - **Cyber Security**: a ten-phase roadmap on a level map (Networking → Linux → Cyber Security Fundamentals → Web Security → Recon & Scanning → Vulnerability Assessment & Pentesting → Digital Forensics → Malware & RE → SOC / Blue Team → Advanced)
  - **EEE**: scanned hand notes with a page-by-page reader
- Live backgrounds: a circuit trace that lights up as you scroll, matrix rain in the Vault, sonar waves in Contact
- Dark by default with a light-theme toggle; responsive; respects reduced-motion settings

## Tech

Plain **HTML, CSS and JavaScript** in one `index.html` — no framework and no build step.

```
index.html          the whole site
images/             photos and certificates (WebP)
notes/<note-id>/    scanned note pages: p001.webp, p002.webp, …
```

## Run locally

Open `index.html` in a browser.

## Publish with GitHub Pages

**Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.**
The site goes live at `https://codersakib1.github.io/portfolio/`.

## Edit content

Editable lists are near the bottom of `index.html`, under **EDIT YOUR CONTENT HERE**: `EMAIL`, `SOCIALS`, `SKILLS`, `PROJECTS`, `CERTIFICATES`, `REEL` and `WHOAMI`.

### Add a note to the Knowledge Vault

Copy one `<script type="text/markdown" …>` block inside the `#vault` section and change its fields:

| Field | Meaning |
|---|---|
| `data-id` | short unique name (used in the link, e.g. `#note-my-note`) |
| `data-cat` | `p1` … `p10` for the cyber phases, or `eee` |
| `data-kind` | `mine`, `reading` or `hand` |
| `data-pages` / `data-dir` | for scanned notes: page count and folder (`notes/<id>`) |

Write the note in Markdown between the tags, or add page images to `notes/<id>/`.

---
© 2026 Md Sheybul Alif Sakib
