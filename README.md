# 🏦 NPS Retirement Corpus Calculator

> **Calculate your NPS retirement wealth instantly — right here in this README!**

---

## 🧮 Live Calculator

<!-- 
  ✅ HOW TO ENABLE THE LIVE CALCULATOR IN YOUR README:
  After deploying to GitHub Pages, replace YOUR-USERNAME below with your GitHub username.
  The calculator will be fully interactive inside this README on GitHub.
-->

<p align="center">
  <a href="https://YOUR-USERNAME.github.io/nps-calculator/" target="_blank">
    <img src="https://img.shields.io/badge/Open%20Full%20Calculator-→-f0a500?style=for-the-badge&labelColor=0d0b1a&color=f0a500" alt="Open Calculator" />
  </a>
</p>

> **👆 Click above to open the full interactive calculator**, or embed it below once GitHub Pages is live:

```
https://YOUR-USERNAME.github.io/nps-calculator/
```

---

## 📊 Quick Estimate Table

> Monthly Investment: **₹10,000** | Start Age: **30** | Retirement Age: **60** | Return: **10% p.a.**

| Annuity % | Total Corpus | Lump Sum | Monthly Pension |
|:---------:|:------------:|:--------:|:---------------:|
| 40% (min) | **₹2.27 Cr** | ₹1.36 Cr | ~₹45,300/mo |
| 60% | **₹2.27 Cr** | ₹90.8 L | ~₹68,000/mo |
| 80% | **₹2.27 Cr** | ₹45.4 L | ~₹90,700/mo |
| 100% | **₹2.27 Cr** | ₹0 | ~₹1,13,500/mo |

---

## 📈 How NPS Works

```
Every Month                At Retirement (Age 60)
─────────────              ───────────────────────
You invest ₹10,000    →    Total Corpus: ~₹2.27 Cr
                           │
                           ├─ 40% → Annuity → Monthly Pension
                           └─ 60% → Lump Sum (TAX FREE)
```

**Formula used:**

```
FV = P × [((1 + r)^n - 1) / r] × (1 + r)

Where:
  P = Monthly investment
  r = Monthly interest rate (annual rate / 12)
  n = Total months (years × 12)
```

---

## 🇮🇳 NPS Key Rules (PFRDA)

| Rule | Detail |
|------|--------|
| **Minimum annuity** | 40% of corpus must buy annuity |
| **Maximum lump sum** | 60% can be withdrawn tax-free |
| **Retirement age** | Default 60 years (extendable to 75) |
| **Tax benefit** | 80CCD(1B): Extra ₹50,000 deduction |
| **Account type** | Tier 1 (locked) / Tier 2 (flexible) |

### Historical NPS Returns (Tier 1, Equity — Scheme E)

| Fund Manager | 1Y | 3Y | 5Y | 10Y |
|---|---|---|---|---|
| SBI Pension | ~14% | ~13% | ~14% | ~12% |
| HDFC Pension | ~15% | ~14% | ~15% | ~13% |
| ICICI Pru | ~14% | ~13% | ~14% | ~12% |
| UTI Retirement | ~13% | ~12% | ~13% | ~11% |

> *Returns are approximate historical figures and not guaranteed.*

---

## 🚀 Deploy Your Own

### Option 1: GitHub Pages (Recommended — Free, Zero Config)

```bash
# 1. Fork or clone this repo
git clone https://github.com/YOUR-USERNAME/nps-calculator.git
cd nps-calculator

# 2. Push to GitHub
git add .
git commit -m "🚀 Deploy NPS Calculator"
git push origin main

# 3. Enable GitHub Pages
# Go to: Settings → Pages → Source → main branch → / (root) → Save

# 4. Your calculator is live at:
# https://YOUR-USERNAME.github.io/nps-calculator/
```

### Option 2: Netlify (Drag & Drop)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `index.html` file
3. Done — live in seconds!

### Option 3: Vercel

```bash
npx vercel --prod
```

---

## 📁 Project Structure

```
nps-calculator/
├── index.html      ← Complete calculator (single file, no dependencies)
└── README.md       ← This file
```

**No npm. No build step. No dependencies.** Pure HTML + CSS + JavaScript. Works everywhere.

---

## ✨ Features

- 🎚️ **6 interactive sliders** — monthly SIP, age, returns, annuity %
- 📊 **Live bar chart** showing corpus growth year by year
- 💰 **Instant results** — corpus, lump sum, monthly pension
- 📱 **Mobile responsive** — works on any device
- ⚡ **Zero dependencies** — single HTML file, loads instantly
- 🇮🇳 **Indian number formatting** — Lakhs and Crores

---

## 🤝 Contributing

PRs welcome! Ideas for improvement:
- [ ] Add inflation-adjusted returns
- [ ] Compare NPS vs PPF vs ELSS
- [ ] Add tax savings calculator
- [ ] Dark/light theme toggle
- [ ] Share results as URL

---

## ⚠️ Disclaimer

This calculator is for **educational purposes only**. NPS returns are market-linked and not guaranteed. Annuity rates vary by insurer and time of purchase. Consult a SEBI-registered financial advisor before making investment decisions.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<p align="center">
  Made with ❤️ for Indian investors &nbsp;|&nbsp;
  <a href="https://YOUR-USERNAME.github.io/nps-calculator/">🚀 Live Demo</a>
</p>
