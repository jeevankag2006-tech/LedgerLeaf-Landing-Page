# LedgerLeaf — SaaS Landing Page

> Make bills, send reminders, get paid sooner.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0F7B5F?style=flat-square)](https://jeevankag2006-tech.github.io/LedgerLeaf-Landing-Page/)
[![Figma Design](https://img.shields.io/badge/Design-Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)](https://www.figma.com/design/rf5rgDEnpSwxsXRQWRdlzo)
[![Workora](https://img.shields.io/badge/Workora-UI%2FUX%20Task%205-10231C?style=flat-square)](#project-overview)
[![HTML5](https://img.shields.io/badge/HTML5-CSS3%20%2B%20JS-E34F26?style=flat-square&logo=html5&logoColor=white)](#technology-stack)

## Project overview

LedgerLeaf is a fictional billing and business-management SaaS concept for small retailers. This project was developed for **Workora UI/UX Design — Task 5: Landing Page Design**. It translates the supplied product brief into a conversion-oriented, responsive landing page with an editable Figma design, interactive web implementation, visual assets and developer handoff.

The design emphasizes a clear value proposition, accessible navigation, transparent pricing and a consistent visual identity.

## Deliverables

| Resource | Link |
| --- | --- |
| Interactive live website | [Open live demo](https://jeevankag2006-tech.github.io/LedgerLeaf-Landing-Page/) |
| Editable Figma design | [Open Figma file](https://www.figma.com/design/rf5rgDEnpSwxsXRQWRdlzo) |
| Full-page render | [View PNG — 1440 × 4621 px](./LedgerLeaf-full-page.png) |
| Source code | [index.html](./index.html) |
| Local Figma importer | [figma-import](./figma-import/) |

## Design preview

[![LedgerLeaf full-page landing page preview](./LedgerLeaf-full-page.png)](./LedgerLeaf-full-page.png)

## Key features

- **Conversion-focused hero:** clear headline, supporting copy, primary and secondary calls to action, and a product dashboard mockup.
- **Product benefits:** six feature cards describing the fictional SaaS offering.
- **Transparent pricing:** three plans with an interactive monthly/yearly billing switch.
- **Social proof:** illustrative customer stories and brand logos from the supplied task kit.
- **FAQ:** eight expandable questions using native HTML disclosure elements.
- **Visual polish:** gradient highlights, glass-inspired surfaces, card hover transitions and consistent spacing.
- **Responsive layout:** browser-based presentation for desktop and smaller screens.
- **Developer handoff:** design specifications, brand color styles, editable Figma layers and pricing/FAQ interaction states.

## Design system

| Token | Value | Purpose |
| --- | --- | --- |
| Primary | `#0F7B5F` | Brand and primary actions |
| Ink | `#10231C` | Headings and text |
| Mint | `#DFF5EC` | Soft backgrounds and highlights |
| Saffron | `#F2A93B` | Accent and focus indicators |
| White | `#FFFFFF` | Surfaces and contrast |

| Specification | Value |
| --- | --- |
| Desktop design width | 1440 px |
| Grid | 12 columns, 120 px margins, 24 px gutters |
| Typography | Inter |
| Type scale | H1 56, H2 42, H3 20, body 16, caption 13 px |
| Spacing scale | 8 / 16 / 24 / 32 / 48 / 64 px |
| Corner radius | 12–26 px |
| Glass treatment | Translucent white, background blur, subtle stroke and shadow |

### Pricing interaction

| Plan | Monthly | Yearly |
| --- | ---: | ---: |
| Free | ₹0 | ₹0 |
| Shop | ₹299 | ₹2,990 |
| Business | ₹799 | ₹7,990 |

These are illustrative prices from the fictional product brief, not a commercial offer.

## Technology stack

- **Design:** Figma, editable layers, design styles and prototype states
- **Frontend:** semantic HTML5, CSS3 and vanilla JavaScript
- **Assets:** supplied SVG illustrations, logos and avatars; PNG product mockup
- **Hosting:** GitHub Pages

No framework, backend, API key or package installation is required to run the web demo.

## Run locally

```bash
git clone https://github.com/jeevankag2006-tech/LedgerLeaf-Landing-Page.git
cd LedgerLeaf-Landing-Page
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. On macOS you may also run `open index.html`.

## Repository structure

```text
LedgerLeaf-Landing-Page/
├── index.html
├── LedgerLeaf-full-page.png
├── README.md
├── README.txt
├── figma-link.txt
├── assets/
│   ├── avatars/
│   ├── icons/
│   ├── logos/
│   └── product-mockup.png
└── figma-import/
    ├── manifest.json
    └── code.js
```

## Figma and developer handoff

The native design has been imported into the linked Figma file and sharing is configured for viewing. The canvas contains the desktop landing page, handoff specifications and pricing/FAQ state layouts.

For reproduction in a separate Figma file, open Figma Desktop and use **Plugins → Development → Import plugin from manifest**, select `figma-import/manifest.json`, and run **LedgerLeaf Task 5 Import**. The plugin creates editable text and shapes alongside image assets and handoff content.

The supplied PNG is a browser render, not a native Figma export. Browser pricing and FAQ interactions were tested; Figma prototype interactions should be checked in Present mode. Hover behavior is implemented in the browser and documented in the Figma handoff.

## Validation and scope

- Public GitHub repository and successful GitHub Pages deployment.
- Live website returned HTTP 200 during verification.
- Full-page PNG dimensions verified at 1440 × 4621 px.
- Figma plugin manifest and JavaScript syntax checked.
- Native Figma import and view-sharing settings confirmed through screenshots.

This is a UI/UX demonstration, not a production billing system. Login, trials, checkout, invoice processing and other SaaS capabilities are illustrative. Customer names, testimonials and product claims are fictional. No conversion-rate or formal accessibility audit results are claimed.

## Author

**Jeevan V** — UI/UX design and frontend implementation  
[GitHub profile](https://github.com/jeevankag2006-tech)

*Created for Workora UI/UX Design — Landing Page Design milestone. Product brief and supplied assets are credited to the Workora task kit.*
