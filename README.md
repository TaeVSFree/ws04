# 📊 Business & Stock Analysis

> วิเคราะห์งบการเงินและหุ้นไทย ด้วย Python — ครบตั้งแต่ดึงข้อมูลจนถึง Report

---

## 🚀 Tech Stack

| เครื่องมือ | เวอร์ชัน | หน้าที่ |
|---|---|---|
| 🐍 Python | 3.11 | ภาษาหลัก |
| 🐼 pandas | 2.x | จัดการข้อมูล |
| 🔢 numpy | latest | คำนวณตัวเลข |
| 📈 matplotlib / seaborn | latest | วาด Chart |
| 📉 yfinance | latest | ดึงข้อมูลหุ้น |
| 🌐 requests | latest | เรียก API |
| 📓 Jupyter Lab | latest | สำรวจข้อมูล |
| 🗄️ SQLAlchemy + PostgreSQL | optional | จัดเก็บ DB |

---

## 📁 โครงสร้างโปรเจกต์

```
ws04/
├── 📂 data/
│   ├── 🔒 raw/          # ข้อมูลต้นฉบับ — ห้ามแก้ไขหรือลบ
│   └── ✅ processed/    # ข้อมูลหลัง clean
├── 📂 notebooks/        # Jupyter notebooks
├── 📂 output/           # ผลลัพธ์, charts, reports
├── 📂 tests/            # Unit tests
├── 📄 main.py           # Entry point
├── 📄 requirements.txt  # Dependencies
├── 📄 CLAUDE.md         # คำแนะนำสำหรับ Claude Code
└── 📄 README.md
```

---

## ⚡ Quick Start

```bash
# 1. ติดตั้ง dependencies
pip install -r requirements.txt

# 2. รัน analysis script
python main.py

# 3. เปิด Jupyter Lab (สำรวจข้อมูล)
jupyter lab
```

---

## 🧪 Testing

```bash
# รัน unit tests ทั้งหมด
pytest tests/ -v
```

---

## 🇹🇭 Thai Market Context

- 📌 หุ้นไทยใช้ suffix `.BK` เช่น `PTT.BK`, `KBANK.BK`, `SCB.BK`
- 📅 ปีในรายงานใช้ **พ.ศ.** (ค.ศ. + 543)
- 💰 สกุลเงิน: **บาท (THB)** — format: `1,234,567.00`

---

## 📐 Coding Standards

- 💬 Comment และ docstring **เขียนเป็นภาษาไทย**
- 🔤 ชื่อตัวแปรใช้ภาษาอังกฤษ **snake_case**
- 💾 บันทึกผลลัพธ์ทุกอย่างที่ `output/`
- 🖊️ ใช้ **f-string** แทน `.format()`
- 🪵 ใช้ `logging` แทน `print()` ใน production

---

## ⚠️ Gotchas

> สิ่งที่ต้องระวังในโปรเจกต์นี้

- 🚫 **ห้ามแก้ไขหรือลบ** ไฟล์ใน `data/raw/`
- ⏱️ ข้อมูลจาก **yfinance** อาจ delay สูงสุด **15 นาที**
- 🪵 ใช้ `logging` เสมอ — ไม่ใช้ `print()` ใน production code

---

## 📬 Contact

สอบถามเพิ่มเติมได้ที่ **amto1515@gmail.com**
