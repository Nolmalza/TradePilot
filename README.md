# TradePilot — EA เทรดทองคำอัตโนมัติ (XAUUSD)

EA สำหรับ MetaTrader 5 ที่เทรด XAUUSD ได้ทั้งตลาดเทรนด์และไซด์เวย์ พร้อม AI Advisory, Dashboard เรียลไทม์, ระบบกรองข่าว และระบบจัดการความเสี่ยงอัตโนมัติ

🌐 **หน้าเว็บ:** [https://nolmalza.github.io/TradePilot/](https://nolmalza.github.io/TradePilot/)

## ดาวน์โหลด

**เวอร์ชันล่าสุด — v1.16 (แนะนำ)**

| ไฟล์ | ระดับความเสี่ยง |
|---|---|
| `TradePilot_v1.16.ex5` | EA (compiled) |
| `TradePilot_v1.16_lot025_cap10.set` | lot 0.25 · เก็บกำไรเร็ว $10 (แนะนำ) |
| `TradePilot_v1.16_lot012_cap10.set` | lot 0.12 · กลาง (ทุน ~$5,000) |
| `TradePilot_v1.16_lot005_cap10.set` | lot 0.05 · ต่ำ (ทุน ~$2,000) |

> ผล Backtest v1.16 (2022–2026 · XAUUSD M5 · $10,000): กำไรรวม **+$38,128** (ROI +381%) · MaxDD 9.61% · PF 1.25 · win 79–90%/ปี · 11,138 ไม้
>
> 📊 หน้าผล Backtest: [v1.16](ea/backtest-v1.16.html) · [v1.15 Beta](ea/backtest-v1.15.html) · [v1.14](ea/backtest-v1.14.html)

**เวอร์ชันเดิม — v1.14 / v1.15 Beta**

| ไฟล์ | ระดับความเสี่ยง |
|---|---|
| `TradePilot_v1.14.ex5` | EA (compiled) |
| `TradePilot_v1.14_lot001.set` | ต่ำ (lot 0.01) |
| `TradePilot_v1.14_lot003.set` | กลาง (lot 0.03) |
| `TradePilot_v1.14_lot005.set` | สูง (lot 0.05) |
| `TradePilot_v1.14_lot007.set` | สูงมาก (lot 0.07) |

ดูวิธีติดตั้งและตั้งค่าได้ที่ `release/คู่มือการใช้งาน-TradePilot-v1.16.txt` (v1.16) หรือ `release/คู่มือการใช้งาน-TradePilot-v1.14.txt` (v1.14)

## หมายเหตุ

- ไฟล์ทั้งหมดอยู่ในโฟลเดอร์ `release/` (เฉพาะ compiled `.ex5` + set-files — ไม่มี source code)
- ต้องได้รับการอนุมัติ license ก่อนจึงจะรันได้

## คำเตือนความเสี่ยง

การเทรดมีความเสี่ยงสูง ผู้ใช้งานรับความเสี่ยงเองทั้งหมด ผลลัพธ์ในอดีตไม่ได้การันตีผลลัพธ์ในอนาคต
