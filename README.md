# ଓଡ଼ିଆ ସମୟ — Odia Numerals Clock

<p align="center">
  <svg xmlns="http://www.w3.org/2000/svg" width="120" height="120" viewBox="0 0 120 120">
    <circle cx="60" cy="60" r="56" fill="#141428" stroke="#ff6b35" stroke-width="4"/>
    <!-- Tick marks -->
    <line x1="60" y1="8" x2="60" y2="18" stroke="#ff6b35" stroke-width="3"/>
    <line x1="60" y1="102" x2="60" y2="112" stroke="#ff6b35" stroke-width="3"/>
    <line x1="8" y1="60" x2="18" y2="60" stroke="#ff6b35" stroke-width="3"/>
    <line x1="102" y1="60" x2="112" y2="60" stroke="#ff6b35" stroke-width="3"/>
    <!-- Hour hand -->
    <line x1="60" y1="60" x2="60" y2="36" stroke="#ff6b35" stroke-width="4" stroke-linecap="round"/>
    <!-- Minute hand -->
    <line x1="60" y1="60" x2="82" y2="60" stroke="#ff6b35" stroke-width="3" stroke-linecap="round"/>
    <circle cx="60" cy="60" r="4" fill="#ff6b35"/>
    <text x="60" y="75" text-anchor="middle" font-size="28" font-family="serif" fill="#e8e8f0">୧୨</text>
  </svg>
</p>

<p align="center">
  <a href="https://soumendrak.github.io/odia-numerals-clock/" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/GitHub%20Pages-live-orange?style=flat-square&logo=github&logoColor=white" alt="GitHub Pages"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/HTML5-✔-brightgreen?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/zero%20dependencies-✓-success?style=flat-square" alt="Zero Dependencies">
</p>

> **A live clock in Odia (Oriya) script — numerals, days, months, and spoken time.**

A polished, single-file HTML clock that displays the current time using **Odia numerals** (୦ ୧ ୨ ୩ ୪ ୫ ୬ ୭ ୮ ୯), with full day-of-week and date localisation. Toggle between 12‑hour and 24‑hour formats, or switch to **spoken time mode** for time written out in Odia words.

This is the sister project to **[dayleft](https://soumendrak.github.io/dayleft/)** — the Odia time companion.

---

## 🌐 Live Demo

**→ [soumendrak.github.io/odia-numerals-clock/](https://soumendrak.github.io/odia-numerals-clock/)**

Deployed via GitHub Pages. Open in any browser — zero setup required.

---

## ✨ Features

- **🕐 Live digital clock** — updates every second, displayed in Odia numerals
- **📅 Day & date** — day of week and date in full Odia (e.g. *ସୋମବାର, ୧୨ ମାର୍ଚ୍ଚ ୨୦୨୬*)
- **🔄 12h / 24h toggle** — switch between ପୂର୍ବାହ୍ନ/ଅପରାହ୍ନ and 24-hour display
- **🗣️ Spoken time mode** — renders time as Odia words (e.g. *ଦଶ ଘଣ୍ଟା ପଚାଶ ମିନିଟ*)
- **🎨 Dark theme** — modern dark UI with orange (ସିନ୍ଦୂର) accent
- **🪷 Decorative OM (୐)** — subtle traditional motif as a design element
- **📱 Responsive** — works on mobile, tablet, and desktop
- **📦 Zero dependencies** — single HTML file, no CDN, no frameworks
- **♿ Accessible** — proper lang attribute, semantic structure

---

## 🧠 Pipeline

```mermaid
flowchart LR
    A["🕐 Date/Time API<br/><code>new Date()</code>"] --> B["⏱ Extract fields<br/>hr · min · sec · day · month · year"]
    B --> C{"Mode?"}
    C -->|"Numerals"| D["🔢 Odia numeral mapping<br/><code>2 → ୨, 10 → ୧୦</code>"]
    C -->|"Words"| E["📖 Odia number words<br/><code>2 → ଦୁଇ, 10 → ଦଶ</code>"]
    D --> F["🖥️ Render clock<br/>HH:MM:SS in Odia digits"]
    E --> F
    B --> G["📅 Odia calendar mapping<br/>day → ମଙ୍ଗଳବାର, month → ମାର୍ଚ୍ଚ"]
    G --> H["🖥️ Render date<br/>day + date in Odia"]
    F --> I["🎯 Display"]
    H --> I
```

---

## 🔢 Odia Numerals

| Numeral | Odia Digit | Pronunciation (Romanised) |
|:-------:|:----------:|:-------------------------:|
|    0    |     ୦     | śūnya (shoonya)           |
|    1    |     ୧     | eka                       |
|    2    |     ୨     | dui                       |
|    3    |     ୩     | tini                      |
|    4    |     ୪     | cāri (chaari)             |
|    5    |     ୫     | pāñca (paancha)           |
|    6    |     ୬     | chhaa                     |
|    7    |     ୭     | sāta (saata)              |
|    8    |     ୮     | āṭha (aatha)              |
|    9    |     ୯     | naa                       |

---

## 📁 File Structure

```
odia-numerals-clock/
├── index.html      ← Single-file application (all CSS & JS inline)
└── README.md       ← This file
```

Deploy by pushing to a `gh-pages` branch or any GitHub Pages source.

---

## 🚀 Usage

1. Open `index.html` in any modern browser, **or**
2. Visit the [live demo](https://soumendrak.github.io/odia-numerals-clock/).
3. Click **୨୪‑ଘଣ୍ଟା** / **୧୨‑ଘଣ୍ଟା** to toggle format.
4. Click **ଶବ୍ଦରେ** to hear (read) the time in Odia words.

---

## 📄 License

```
MIT License

Copyright (c) 2026 Soumendra Kumar Sahoo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<p align="center">
  <sub>Built with ❤️ using Odia script · ୐</sub>
</p>
