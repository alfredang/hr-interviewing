<div align="center">

# HR Interview Question Generator

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Build](https://img.shields.io/badge/No%20Build-Single%20File-brightgreen)](#)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

**A single-file, zero-build interactive HR tool to generate structured, candidate-tailored interview questions from a CV, job description, and salary range.**

[Live Demo](https://alfredang.github.io/hr-recruitment/) · [Report Bug](https://github.com/alfredang/hr-recruitment/issues) · [Request Feature](https://github.com/alfredang/hr-recruitment/issues)

</div>

## Screenshot

![Screenshot](screenshot.png)

## About

The **HR Interview Question Generator** helps HR personnel design rigorous, role-specific interview plans in seconds. Paste a candidate's CV and a job description, set the salary range and interview level, and the tool produces a fully structured interview pack: a CV ↔ JD match analysis, 15+ tailored questions across eight competency areas, and a printable HR interview guide with scripts and a recommendation checklist.

Question generation runs locally by default, or you can plug in your own **OpenAI** or **MiniMax** API key for AI-written, candidate-specific questions.

The entire app is **one self-contained `index.html` file** — no build step, no framework, no backend. It runs anywhere a browser does.

### Key Features

| Feature | Description |
|---|---|
| 📋 Setup form | Candidate name, drag-and-drop CV upload (auto-extracts `.txt`), JD textarea, salary range, level, focus areas |
| 🎯 CV ↔ JD analysis | Match score (0–100), matching/missing skills, salary alignment, seniority fit, concerns |
| ❓ Question generation | 15+ questions across 8 categories (Background, Role Fit, Skills, Behavioural, Culture, Salary, Red Flags, Closing) |
| 🔍 Question controls | Live search, category filter, shortlist ★, hide, copy, per-question HR notes |
| 📄 Interview guide | Auto-built guide with opening/salary/closing scripts, core questions, recommendation checklist — copy / download `.txt` / print |
| 📊 Dashboard | Match score, missing skills, shortlisted count, readiness pill (Strong Fit / Ready / Needs Tech Review / Salary Review / Mismatch) |
| 🌗 Theme | Light default + dark mode, persisted to `localStorage` |
| 🤖 AI generation | Optional OpenAI (GPT-4o-mini) or MiniMax (M2.7) question generation, with automatic fallback to the built-in engine |
| 🔐 API key panel | Per-provider key storage with show/hide, save and clear — keys never leave your browser except to call that provider |
| 📱 Responsive | Mobile-friendly grid layout with sticky tab nav |

## Tech Stack

| Category | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (CSS variables for theming, Grid, conic-gradient gauge, `@media print`) |
| Logic | Vanilla JavaScript (ES2020, single IIFE, no frameworks) |
| Storage | `localStorage` (per-provider API keys + provider choice + theme) |
| Files | `FileReader` API, drag-and-drop, `Blob` downloads, `navigator.clipboard` |
| AI (optional) | OpenAI / MiniMax chat-completions REST APIs via `fetch` |
| Hosting | GitHub Pages (static) |

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    index.html (single file)                │
├────────────────────────────────────────────────────────────┤
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │  Setup Tab   │   │ Analysis Tab │   │ Questions Tab│    │
│  │ form + CV    │──▶│ score gauge  │──▶│ cards + ctrl │    │
│  └──────┬───────┘   └──────────────┘   └──────┬───────┘    │
│         │                                      │            │
│         ▼                                      ▼            │
│  ┌──────────────────────────────┐    ┌──────────────────┐  │
│  │   Matching Engine (JS)       │    │ Interview Guide  │  │
│  │  • extractSkills()           │    │ • scripts        │  │
│  │  • computeMatch()            │    │ • core Qs        │  │
│  │  • analyzeSalaryAlignment()  │    │ • copy/dl/print  │  │
│  │  • analyzeSeniorityFit()     │    └──────────────────┘  │
│  └──────────────────────────────┘                          │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────────────────────┐                          │
│  │   Question Templates (JS)    │                          │
│  │  8 categories × N templates  │                          │
│  └──────────────────────────────┘                          │
│                                                             │
│  callProviderAPI(system, user) ◀── OpenAI / MiniMax (opt.) │
└────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  localStorage   │  hriq.token.<provider>,
   │                 │  hriq.provider, hriq.theme
   └─────────────────┘
```

## Project Structure

```
hr-recruitment/
├── index.html        # The entire app (HTML + CSS + JS)
├── screenshot.png    # README screenshot
└── README.md
```

## Getting Started

### Prerequisites

A modern browser. That's it.

### Run Locally

```bash
git clone https://github.com/alfredang/hr-recruitment.git
cd hr-recruitment
open index.html        # macOS
# or simply double-click index.html
```

For a local server (recommended for clipboard / file APIs):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

### Try It

1. Click **Load Sample Data** to populate the form with a Senior Backend Engineer example
2. Click **✨ Generate Interview Questions**
3. Explore the **CV Match**, **Questions**, and **Interview Guide** tabs

## Deployment

This repo deploys automatically to **GitHub Pages** via a GitHub Actions workflow on every push to `main`.

To deploy your own fork:
1. Fork the repo
2. Settings → Pages → Source: **GitHub Actions**
3. Push to `main` — your site will be live at `https://<your-user>.github.io/hr-recruitment/`

You can also drop `index.html` into any static host (Netlify, Vercel, Cloudflare Pages, S3, an `<iframe>`, a USB stick).

## AI Generation (optional)

By default the app generates questions with its built-in, rule-based engine — no API key, no network calls. In **Settings** you can switch the generation mode to an AI provider:

| Mode | Model | Key required |
|---|---|---|
| Local mode | built-in template engine | No |
| OpenAI | `gpt-4o-mini` | Yes |
| MiniMax | `MiniMax-M2.7` | Yes |

Keys are stored **per provider** in `localStorage` and are sent only to that provider's API. If a request fails — bad key, network error, or an unparseable response — the app shows the reason and falls back to the local engine, so generation never dead-ends.

> **Note:** the browser calls the provider API directly, so the key is visible to anyone with access to the browser's devtools. Use a training key with a low spend limit, not a production key.

## Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/my-improvement`)
3. Commit your changes
4. Open a Pull Request

Issues and feature requests welcome via [GitHub Issues](https://github.com/alfredang/hr-recruitment/issues).

## License

MIT — free to use, modify, and distribute.

## Developed By

**Tertiary Infotech Academy Pte. Ltd.** — [tertiarycourses.com.sg](https://www.tertiarycourses.com.sg)

## Acknowledgements

- Built with vanilla web standards — no frameworks were harmed in the making of this app
- Question structure inspired by competency-based and STAR interviewing best practices

---

<div align="center">

⭐ If this tool helps your hiring process, please consider starring the repo!

</div>
