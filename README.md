# Apoorva S — Developer Portfolio

A single-page personal portfolio with a warm, sunlit notebook aesthetic, built for **Apoorva S** — Aspiring Software Engineer, AI/ML & Web Builder (B.E. CSE '27, SJB Institute of Technology, Bangalore).

---

## Highlights & Features

- **Three Selectable Moods:** Switch between *Morning Linen*, *Golden Hour*, and *Quiet Dusk* themes, persisted via `localStorage`.
- **Interactive Project Showcases & Story Drawers:**
  - **EcoChainAI: A Digital Circular Economy Framework for Intelligent Waste Recovery** *(Major Academic Project · 1st Place, National Level Project Expo 2026, SJBIT)* — includes an interactive waste-sorting flow demo.
  - **AI Career Mentor & Resume Analysis Platform** — includes an interactive role-fit keyword matcher, GitHub repository link, and live deployment link.
  - **Crop Yield Prediction & Disease Detection System** — includes an interactive field postcard and leaf-health meter.
  - **Global Superstore Sales Dashboard (Power BI)** — includes a 5-page dashboard walkthrough with links to the `.pbix` file, exported PDF report, and GitHub repository.
- **Achievements & Certifications Viewer:** Showcases 10 milestones — including **SIH 2025 Finalist**, **National Level Project Expo 2026 (1st Place)**, **NPTEL Elite (91%)**, **UiPath Academy RPA**, and **IBM SkillsBuild Enterprise Design Thinking** — with an in-page modal certificate viewer.
- **Flip-to-Know-Me Card Stack & Toolkit Grid:** Interactive flip cards and categorized technical skills (Languages, Core CS, Backend & Web, Tools/Analytics/Emerging Tech).
- **Academic Timeline & Postcard Contact Form:** Education journey (*B.E. CSE*, *PUC*, *SSLC*), one-click email copy, and a `mailto:` postcard composer.
- **Accessible & Lightweight:** Semantic HTML, keyboard-accessible dialogs, scroll progress ribbon, and `prefers-reduced-motion` support.

---

## Tech Stack

- **HTML5, CSS3, Vanilla JavaScript** — self-contained in a single `index.html` file with zero build step or external JS frameworks.
- **Typography:** [Google Fonts](https://fonts.google.com/) (`Fraunces`, `Plus Jakarta Sans`, `Caveat`).

---

## Project Structure

```text
.
├── index.html   # Complete single-file portfolio application
└── README.md    # Project documentation
```

---

## Running Locally

Because there is no build step, you can preview the portfolio in either of two ways:

1. **Direct open:** Open `index.html` directly in any modern web browser.
2. **Local static server (optional):**
   ```bash
   npx serve .
   ```

---

## Customizing Certificates

Certificate metadata is configured in the `CERTIFICATES` object inside `index.html`:

- `imageUrl`: Path or direct image/PDF URL to override the embedded certificate preview.
- `externalUrl`: Destination URL opened by the **"Open Certificate in New Tab"** button.

> **Privacy note:** Embedded certificate images in `index.html` are base64-encoded. Before publishing to a public repository, review and redact any personal details (such as photos, roll numbers, or QR codes) you do not wish to expose.

---

## Deployment

- **Vercel:** Connect the GitHub repository (`appu-shoo/my-portfolio`) in Vercel or deploy directly with `vercel --prod` (no build command or output directory override needed).
- **GitHub Pages:** Enable Pages in repository **Settings → Pages** from the `main` branch (`/ (root)`).

---

## Contact

- **Email:** [apoorvaa640@gmail.com](mailto:apoorvaa640@gmail.com)
- **GitHub:** [github.com/appu-shoo](https://github.com/appu-shoo)
- **LinkedIn:** [linkedin.com/in/apoorva-s-a2208a357](https://www.linkedin.com/in/apoorva-s-a2208a357)
