# Project: Business & Stock Analysis

Use statements & annual report for financial analysis and stock analysis

## Tech Stack

- Python 3.11
- pandas 2.x, numpy, matplotlib, seaborn
- yfinance (ข้อมูลหุ้น), requests (API calls)
- Jupyter Lab (ผ่าน VS Code)
- SQLAlchemy + PostgreSQL (ถ้ามี DB)

## Key Commands

```bash
python main.py              # รัน analysis script
jupyter lab                 # เปิด Jupyter
pip install -r requirements.txt  # install deps
pytest tests/ -v            # รัน unit tests
```

## File Structure

- `data/raw/` — ข้อมูลต้นฉบับ (ห้ามแก้)
- `data/processed/` — ข้อมูลหลัง clean
- `output/` — ผลลัพธ์, charts, reports
- `notebooks/` — Jupyter notebooks

## Coding Standards

- comment และ docstring เป็นภาษาไทย
- ตัวแปรชื่ออังกฤษ snake_case
- บันทึกผลลัพธ์ที่ `output/` เสมอ
- ใช้ f-string แทน .format()

## Thai Business Context

- หุ้นไทย suffix .BK เช่น PTT.BK, KBANK.BK
- ปีในรายงานใช้ พ.ศ. (ค.ศ. + 543)
- สกุลเงิน: บาท (THB), format: 1,234,567.00

## Gotchas

- ไฟล์ใน `data/raw/` ห้ามแก้ไขหรือลบ
- อย่าใช้ `print()` ใน production — ใช้ `logging`
- ข้อมูล yfinance อาจ delay 15 นาที
