<div align="center">

# ⬛ THE BLACK NOTEBOOK v7 — VAMPIRE LYXNYX — BLACKOUT

### `LORDONYXX` · Institutional Quant Trade Factory · Bangkok

<a href="https://gentle-tanuki-02ed4d.netlify.app/">
  <img src="https://img.shields.io/badge/LIVE_TERMINAL-gentle--tanuki--02ed4d.netlify.app-e10600?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Terminal"/>
</a>
<a href="https://github.com/LORDONYXX/lyxnyx-quant-lab/actions/workflows/ci.yml">
  <img src="https://github.com/LORDONYXX/lyxnyx-quant-lab/actions/workflows/ci.yml/badge.svg" alt="Quant CI"/>
</a>
<img src="https://img.shields.io/badge/ENGINE-v7_HYBRID_(MR_+_TREND)-00e676?style=for-the-badge&logo=tradingview&logoColor=black" alt="v7 Hybrid"/>
<img src="https://img.shields.io/badge/PLATFORMS-PINE_v5_%7C_MT4_%7C_MT5_%7C_PYTHON-00e5ff?style=for-the-badge" alt="Platforms"/>
<img src="https://img.shields.io/badge/GPU_ML-RTX_2060_CUDA_%7C_NUMBA_JIT-76b900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA"/>
<img src="https://img.shields.io/badge/AUDIT-ZERO_LOOKAHEAD_PASSED-ffd600?style=for-the-badge" alt="Zero Lookahead"/>

> *"เขียนชื่อตลาดลงในสมุดเล่มนี้ ไม่ใช่ด้วยการเดา — แต่ด้วยคณิตศาสตร์ สถิติ Out-of-Sample และระบบที่วัดผลเป็น R ได้ทุกไม้"*

</div>

---

```text
╔══════════════════════════════════════════════════════════════════════╗
║  RULES OF THE BLACK NOTEBOOK v7 (INSTITUTIONAL QUANT PROTOCOL)       ║
║  ──────────────────────────────────────────────────────────────────  ║
║  1. Zero-Lookahead Only — สัญญาณปิดแท่งจริง (barstate.isconfirmed)    ║
║     เข้าออเดอร์ที่ Next-Bar Open เท่านั้น · MTF ต้อง [1] + confirmed   ║
║  2. Dual-Engine Hybrid — Trend Follow รันเทรนด์ใหญ่ + Mean Reversion  ║
║     เก็บจังหวะย่อ + โปรโมตไม้ MR->Trend Runner อัตโนมัติ               ║
║  3. Vol-Target Confidence Sizing + Adaptive DD Throttle (0.5x @12%)  ║
║  4. Stress-Test Every Edge — Commission + Spread + 2x Slippage + MC  ║
║  5. Real Sources, Real Timestamps — ไม่มีข้อมูลก็เขียนว่าดึงไม่ได้      ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## 📊 Verified Backtest Scoreboard (2014–2026 · Next-Bar Open + Friction)

> ทดสอบแบบ Bar-for-Bar Python Parity (`Numba @njit`) เทียบของเก่า **v5** vs **v6.3 Trend Only** vs **v7 Hybrid (MR + Trend + Promotion)** ครอบคลุม 4 สินทรัพย์คนละกลุ่ม (Crypto / Tech / S&P 500 / Gold):

| Asset | Legacy v5 (เดิม) | **v6.3 Trend Only** | **★ v7 Hybrid (MR + Trend + Promo)** | **v7 OOS Sharpe** | **2x Slippage PF** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **BTC-USD** | `-20.20%` · PF `0.52` | **`+102.18%`** · SR `+0.87` · PF **`2.04`** | **`+85.06%`** · SR `+0.78` · PSR **`99.7%`** · WR `57.9%` · DD `14.3%` | **`+0.74`** | **`1.50`** |
| **SPY** | `-2.49%` · PF `0.63` | `+21.54%` · SR `+0.32` · PF `1.35` | **`+25.76%`** · SR `+0.36` · PSR **`90.2%`** · WR `60.0%` · DD **`13.8%`** | **`+0.33`** | **`1.24`** |
| **QQQ** | `-0.29%` · PF `0.97` | **`+39.70%`** · SR `+0.49` · PF **`1.53`** | **`+22.98%`** · SR `+0.32` · PSR **`87.2%`** · WR `60.0%` · DD `14.6%` | **`+0.18`** | **`1.18`** |
| **GLD** | `-1.15%` · PF `0.90` | `+1.19%` · PF `1.04` · OOS `+0.80` | **`+0.56%`** (OOS **`+16.55%`**) · WR `54.4%` · DD `16.2%` | **`+0.88`** | `0.93` |

---

## 🏗️ Vampire Quant Factory Architecture

```mermaid
flowchart LR
    A["Market Feeds\n(Binance / Yahoo / CoinGecko / MT4-5)"] --> B["Quant Math Engine\nCanonical Ehlers MESA · FFD(d=0.4)\nVR-Hurst · GK Vol · RSI(2) · IBS"]
    B --> C["3-State Causal Regime\nLow-Vol Trend | High-Vol Breakout | Chop"]
    C --> D["Engine 1: Trend Follow\nMacro-Gated MESA + Pullback\n35% TP1 BE + Chandelier Trail"]
    C --> E["Engine 2: Mean Reversion\nVol-Crash Guarded Snapback\nFast EMA(10) Exit"]
    E -->|"★ MR->Trend Promotion"| D
    D --> F["Execution Stack (100% Parity)\nTradingView Pine v7 · MT4 .ex4 · MT5 .ex5"]
    B --> G["RTX 2060 CUDA ML Lab\nCausal HMM + LightGBM/CatBoost/PyTorch\nPurged CV · MLflow · 1,000-Run MC"]
    F --> H["Live Web Terminal (10 Pages)\ngentle-tanuki-02ed4d.netlify.app"]
```

---

## 🌐 Live Quant Terminal — 10-Page Suite

| Page | Function | Live Link |
| :--- | :--- | :---: |
| **Main Terminal** | Live Markets, Watchlist, Risk Calc, v7 Hybrid Scoreboard & Downloads | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/index.html) |
| **Strategy + OI** | KP Backtest-Lite, Walk-Forward, Binance OI/Funding, CNN & Crypto F&G | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/strategy.html) |
| **KP v6 Gray-Candle** | Live Gray-Candle Quant Chart with MESA & Regime Overlays | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/terminal-v6.html) |
| **Quant Math 50** | Interactive 50-Formula Quant Workbench (Kelly, Hurst, GARCH, OU, Sharpe) | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/quant-math.html) |
| **Contrarian 3-Layer** | 3-Layer Contrarian Sentiment & Confluence Dashboard | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/contrarian.html) |
| **Gold Flow + OI** | XAUUSD Session Flow, Macro Drivers & Open Interest Profile | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/gold-flow.html) |
| **Trade Journal** | 5-Gate Pre-Trade Checklist, R-Multiple Log & Risk Console | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/journal.html) |
| **Architecture** | Full Factory System Topology & Risk Guardrails | [Open ↗](https://gentle-tanuki-02ed4d.netlify.app/architecture.html) |

---

## 🧰 Public Repositories

| Repository | Focus |
| :--- | :--- |
| [`LORDONYXX/lyxnyx-quant-lab`](https://github.com/LORDONYXX/lyxnyx-quant-lab) | Numba-JIT Backtester, Purged Walk-Forward CV, Deflated Sharpe, Monte Carlo |
| [`LORDONYXX/lyxnyx-quant-brain`](https://github.com/LORDONYXX/lyxnyx-quant-brain) | Agent-Readable Quant Knowledge Brain (9-book chapter summaries with page cites) |
| [`LORDONYXX/lyxnyx-journal`](https://github.com/LORDONYXX/lyxnyx-journal) | Trade Journal Kit (CSV schema, pre-trade/weekly review templates, R-stats) |
| `vampire-trade-rich` *(Private Core)* | Full Web Terminal, KP v7 Hybrid Pine Script + Compiled MT4/MT5 EAs + GPU ML |

---

## 📈 GitHub Telemetry

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=LORDONYXX&show_icons=true&theme=tokyonight&bg_color=0a0a0d&title_color=e10600&icon_color=00e5ff&text_color=e0e0e0&border_color=26262e&hide_border=false" alt="LORDONYXX Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=LORDONYXX&layout=compact&theme=tokyonight&bg_color=0a0a0d&title_color=e10600&text_color=e0e0e0&border_color=26262e&hide_border=false" alt="Top Languages"/>
</div>

---

## 🔐 Security & Operational Discipline

`NO API KEYS IN GIT` · `NO COPYRIGHTED FULL BOOKS IN PUBLIC REPOS` · `DRY-RUN / DEMO FIRST BEFORE LIVE CAPITAL`

<div align="center">

**[⚡ Launch VAMPIRE LYXNYX Quant Terminal](https://gentle-tanuki-02ed4d.netlify.app/)** · **[📊 Strategy + OI Console](https://gentle-tanuki-02ed4d.netlify.app/strategy.html)** · **[∑ Quant Math 50](https://gentle-tanuki-02ed4d.netlify.app/quant-math.html)**

*Research & Quant Engineering Lab of LORDONYXX · Indicative market data only · Not financial advice*

</div>
