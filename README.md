<!--
  วิธีใช้: สร้าง repo ชื่อ LORDONYXX (ตรงกับชื่อผู้ใช้) แบบ Public แล้ววางไฟล์นี้เป็น README.md
  GitHub จะโชว์หน้านี้บนโปรไฟล์ LORDONYXX อัตโนมัติ
-->
<div align="center">

# ⬛ THE BLACK NOTEBOOK — VAMPIRE LYXNYX — BLACKOUT

### `LORDONYXX` · Quant Trade Factory · Bangkok

<img src="https://img.shields.io/badge/LIVE-gentle--tanuki--02ed4d.netlify.app-e10600?style=for-the-badge&logo=netlify&logoColor=white" alt="Live site"/>
<img src="https://img.shields.io/badge/XAUUSD%20%2B%20BTCUSD-111111?style=for-the-badge" alt="Main symbols"/>
<img src="https://img.shields.io/badge/RISK-1%25%20PER%20TRADE-2fe07a?style=for-the-badge" alt="Risk 1 percent"/>
<img src="https://img.shields.io/badge/BOT-DRY--RUN%20FIRST-d9d9d9?style=for-the-badge" alt="Bot dry run"/>

*"เขียนชื่อตลาดลงในสมุดเล่มนี้ ไม่ใช่ด้วยการเดา แต่ด้วยระบบที่วัดผลได้"*

</div>

```
╔══════════════════════════════════════════════════════════════╗
║  RULES OF THE NOTEBOOK                                       ║
║  ──────────────────────────────────────────────────────────  ║
║  1. ชนะด้วยระบบ ไม่ใช่การเดา — หา edge เล็กที่ทำซ้ำได้      ║
║  2. ATR14 คือไม้บรรทัด · SL = 1.5×ATR · TP = 2R / 3R / 4R    ║
║  3. เสี่ยง 1% ต่อไม้ — ไม่มีไม้แก้แค้น ไม่มีไล่ราคา           ║
║  4. ข้อมูลต้องมีแหล่งและเวลา · ดึงไม่ได้ก็เขียนว่าดึงไม่ได้  ║
║  5. วัด expectancy เป็น R ทุกสัปดาห์ ระบบเสื่อม = ปิดก่อน    ║
╚══════════════════════════════════════════════════════════════╝
```

## 🧛 HI-SCORE — โรงงานของผม (ตัวเลขจริง ไม่แต่ง)

| หมวด | ตัวเลขจริง | รายละเอียด |
|---|---|---|
| 📚 คลังความรู้ | **9 เล่ม · 668 หน้า** | quant/trading ค้นหาและอ้างเลขหน้าได้ เก็บไว้ในเครื่อง ไม่ขึ้น Git สาธารณะ |
| 🌐 เว็บสด | **2 หน้า** | หน้าหลัก + หน้า Strategy/OI/Fear&Greed ที่ [gentle-tanuki-02ed4d.netlify.app](https://gentle-tanuki-02ed4d.netlify.app/) |
| 📈 สัญลักษณ์หลัก | **XAUUSD · BTCUSD** | สดทุก 10 วิ + TradingView หลายตลาด/หลาย TF |
| 🧠 ระบบ KP | **ATR+MESA+MACD-v** | Regime Gatekeeper, Master Bias 7 ปัจจัย, Trend Follow + Mean Reversion |

## ⚙️ ระบบที่เขียนชื่อไว้ในสมุด

- **KP Quant Suite v5** — ATR14 (RMA) เป็นไม้บรรทัดความผันผวน
- **MESA (MAMA/FAMA บน hl2)** — จับรอบและทิศของตลาด
- **MACD-v** `(EMA12−EMA26)/ATR26×100` — โซน ±50 / ±150 เป็นตัวเช็คแยกจาก MACD ธรรมดา
- **โหมดสลับตามตลาด** — Trend Follow เมื่อ ADX แข็ง · Mean Reversion เมื่อ ADX อ่อนและ |Z| ≥ 2
- **OI / Funding / Long-Short** — อ่านประกอบทิศ ห้ามใช้เดี่ยวๆ เปิดไม้

## 🏭 Factory Floor

| โฟลเดอร์ | ของข้างใน |
|---|---|
| `website/` | เว็บ VAMPIRE LYXNYX — BLACKOUT ทั้งเว็บ (ขึ้นสดแล้ว) |
| `pine/` | KP + MACD-v สำหรับวางทับกราฟใน TradingView ของคุณเอง |
| `bot/` | โครงบอท Binance — เริ่ม Dry-Run/Testnet เสมอ |
| `data-factory/` | โรงงานข้อมูลส่วนตัว: แชต/โน้ต → corpus ที่ค้นหาได้ (ปิดบัง secret อัตโนมัติ) |
| `research/` | แหล่งที่คัดมาแล้ว + บทเรียน + เครื่องมือคำนวณของเราเอง |
| `docs/` | สถาปัตยกรรม + กติกา 3 ชั้นความเสี่ยง |

## 📖 แหล่งที่ผมศึกษา (คัดเฉพาะที่ใช้จริง)

- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — ปลั๊กข้อมูลมาตรฐานให้ agent
- [keli-wen](https://github.com/keli-wen) — context/harness engineering และไอเดีย Antigravity เป็นลูกจ้างเร็ว
- [DidierRLopes](https://github.com/DidierRLopes) — Fear & Greed สด + การแบ่งข้อมูลตามเวลาไม่ให้รั่ว
- [virattt](https://github.com/virattt) — ทีม agent วิเคราะห์การเงิน แยกหมวก Research/Quant/Risk
- [femtotrader/pandas_talib](https://github.com/femtotrader/pandas_talib) — สูตร indicators ที่เทียบ TradingView ได้
- [clauswilke/dataviz](https://github.com/clauswilke/dataviz) — กราฟที่ดีไม่โกหกด้วยสเกลและสี
- [kruoop-th](https://github.com/kruoop-th) — โครงโปรไฟล์ภาษาไทยที่อ่านง่ายใน 10 วินาที

## 🔐 กฎเหล็ก

`API KEY ไม่เข้า Git เด็ดขาด` · `หนังสือเต็มเล่มไม่ขึ้น Git สาธารณะ` · `บอทเงินจริงเปิดเฉพาะในเครื่องส่วนตัวหลังทดสอบ Dry-Run ผ่าน`

---

<div align="center">

**อยากเห็นของจริง ไม่ต้องอ่านต่อ** → [เปิดเว็บ VAMPIRE LYXNYX — BLACKOUT](https://gentle-tanuki-02ed4d.netlify.app/) · [หน้า Strategy + OI](https://gentle-tanuki-02ed4d.netlify.app/strategy.html)

*โรงงานส่วนตัวของ LORDONYXX · ข้อมูลตลาดเป็น indicative ไม่ใช่คำแนะนำลงทุน · ผลอดีตไม่ยืนยันอนาคต*

</div>
