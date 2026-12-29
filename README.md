<div align="center">

# ⬛ THE BLACK NOTEBOOK v7 — VAMPIRE LYXNYX — BLACKOUT

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=E10600&center=true&vCenter=true&width=700&lines=Systematic+Trader+%7C+Algorithmic+Developer+%7C+Quant+Research;I+build+XAUUSD+%2F+BTC+%2F+US+strategies+%E2%80%94+Pine+v5+%2B+MT4%2F5+EA;Backtesting+%2B+Risk+%2B+Execution+%E2%80%94+measured+in+R" alt="typing intro"/>

### `LORDONYXX` · Systematic Trader · Algorithmic Developer · Quant Research · Bangkok

**What I build** — systematic XAUUSD / BTC / US equity strategies · Pine Script v5 · MetaTrader 4/5 EAs · causal no-lookahead backtests, measured in R not promises.

<a href="https://vampire-trade-rich.pages.dev/">
  <img src="https://img.shields.io/badge/LIVE_TERMINAL-vampire--trade--rich.pages.dev-e10600?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Live Terminal"/>
</a>
<a href="https://github.com/LORDONYXX/lyxnyx-quant-lab/actions/workflows/ci.yml">
  <img src="https://github.com/LORDONYXX/lyxnyx-quant-lab/actions/workflows/ci.yml/badge.svg" alt="Quant CI"/>
</a>
<img src="https://img.shields.io/badge/ENGINE-v7_HYBRID_(MR_+_TREND)-00e676?style=for-the-badge&logo=tradingview&logoColor=black" alt="v7 Hybrid"/>
<img src="https://img.shields.io/badge/PINE_SCRIPT-v5-00e5ff?style=for-the-badge&logo=tradingview&logoColor=black" alt="Pine Script v5"/>
<img src="https://img.shields.io/badge/PYTHON-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/METATRADER-4_%7C_5-dc7a0a?style=for-the-badge" alt="MetaTrader 4/5"/>
<img src="https://img.shields.io/badge/CLOUDFLARE-PAGES-f6821f?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Cloudflare Pages"/>
<img src="https://img.shields.io/badge/TRADINGVIEW-charting-2962ff?style=for-the-badge&logo=tradingview&logoColor=white" alt="TradingView"/>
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
    F --> H["Live Web Terminal (13 Pages)\nvampire-trade-rich.pages.dev"]
```

---

## 🌐 Live Quant Terminal — 13-Page Suite

| Page | Function | Live Link |
| :--- | :--- | :---: |
| **Main Terminal** | Live Markets, Watchlist, Risk Calc, v7 Hybrid Scoreboard & Downloads | [Open ↗](https://vampire-trade-rich.pages.dev/) |
| **Strategy + OI** | LYXNYX Backtest-Lite, Walk-Forward, Binance OI/Funding, CNN & Crypto F&G | [Open ↗](https://vampire-trade-rich.pages.dev/strategy) |
| **LYXNYX v6 Gray-Candle** | Live Gray-Candle Quant Chart with MESA & Regime Overlays | [Open ↗](https://vampire-trade-rich.pages.dev/terminal-v6) |
| **Quant Math 50** | Interactive 50-Formula Quant Workbench (Kelly, Hurst, GARCH, OU, Sharpe) | [Open ↗](https://vampire-trade-rich.pages.dev/quant-math) |
| **Contrarian 3-Layer** | 3-Layer Contrarian Sentiment & Confluence Dashboard | [Open ↗](https://vampire-trade-rich.pages.dev/contrarian) |
| **Gold Flow + OI** | XAUUSD Session Flow, Macro Drivers & Open Interest Profile | [Open ↗](https://vampire-trade-rich.pages.dev/gold-flow) |
| **Trade Journal** | 5-Gate Pre-Trade Checklist, R-Multiple Log & Risk Console | [Open ↗](https://vampire-trade-rich.pages.dev/journal) |
| **Obsidian Quant Deck** | Monochrome Quant Deck · SD Range · Strike OI · Positioning · Sentiment · L2 DOM | [Open ↗](https://vampire-trade-rich.pages.dev/quant-deck) |
| **Regime & Vol Lab** | 3-State HMM · Volatility Cone · Shift(1) Backtest · Alpha Lab | [Open ↗](https://vampire-trade-rich.pages.dev/quant-lab) |
| **Quant Hub + AI** | Vampire Quant Hub — 8 Lords, Anime Skins, AI Quant Copilot | [Open ↗](https://vampire-trade-rich.pages.dev/hub) |
| **Classic Terminal** | 14-Part Legacy + Current Terminal, Greeks, Monte Carlo, CVD/L2 | [Open ↗](https://vampire-trade-rich.pages.dev/classic) |
| **Options Lab** | Options analysis lab | [Open ↗](https://vampire-trade-rich.pages.dev/options-lab) |
| **Architecture** | Full Factory System Topology & Risk Guardrails | [Open ↗](https://vampire-trade-rich.pages.dev/architecture) |

---

## 🔗 Connect

- 🌐 **Live Quant Terminal:** [vampire-trade-rich.pages.dev](https://vampire-trade-rich.pages.dev/)
- 🐙 **GitHub:** [github.com/LORDONYXX](https://github.com/LORDONYXX)
- 💬 **Discord:** [discord.gg/YHpYHwbQb](https://discord.gg/YHpYHwbQb)
- ✈️ **Telegram:** [t.me/coldworldz](https://t.me/coldworldz)

---

## 🧰 Public Repositories

| Repository | Focus |
| :--- | :--- |
| [`LORDONYXX/lyxnyx-quant-lab`](https://github.com/LORDONYXX/lyxnyx-quant-lab) | Numba-JIT Backtester, Purged Walk-Forward CV, Deflated Sharpe, Monte Carlo |
| [`LORDONYXX/lyxnyx-quant-brain`](https://github.com/LORDONYXX/lyxnyx-quant-brain) | Agent-Readable Quant Knowledge Brain (9-book chapter summaries with page cites) |
| [`LORDONYXX/lyxnyx-journal`](https://github.com/LORDONYXX/lyxnyx-journal) | Trade Journal Kit (CSV schema, pre-trade/weekly review templates, R-stats) |
| `vampire-trade-rich` *(Private Core)* | Full Web Terminal, LYXNYX v7 Hybrid Pine Script + Compiled MT4/MT5 EAs + GPU ML |

---

## 📈 GitHub Telemetry

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=LORDONYXX&theme=tokyonight&background=0a0a0d&ring=e10600&fire=e10600&currStreakLabel=00e5ff&sideNums=e0e0e0&sideLabels=e0e0e0&currStreakNum=e0e0e0&border=26262e" alt="GitHub Streak"/>
  <br/>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=LORDONYXX&show_icons=true&theme=tokyonight&bg_color=0a0a0d&title_color=e10600&icon_color=00e5ff&text_color=e0e0e0&border_color=26262e&hide_border=false" alt="LORDONYXX Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=LORDONYXX&layout=compact&theme=tokyonight&bg_color=0a0a0d&title_color=e10600&text_color=e0e0e0&border_color=26262e&hide_border=false" alt="Top Languages"/>
</div>

---

## 🔐 Security & Operational Discipline

`NO API KEYS IN GIT` · `NO COPYRIGHTED FULL BOOKS IN PUBLIC REPOS` · `DRY-RUN / DEMO FIRST BEFORE LIVE CAPITAL`

<div align="center">

**[⚡ Launch VAMPIRE LYXNYX Quant Terminal](https://vampire-trade-rich.pages.dev/)** · **[📊 Strategy + OI Console](https://vampire-trade-rich.pages.dev/strategy)** · **[∑ Quant Math 50](https://vampire-trade-rich.pages.dev/quant-math)**

*Research & Quant Engineering Lab of LORDONYXX · Indicative market data only · Not financial advice*

</div>
