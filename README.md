# Shop Billing System

Itemized bills, discounts and tax, strict input validation, local JSON/CSV storage, search, summaries, exports,
and a modern Streamlit interface. Built for CampusSolve Project #81.

## Run it

```bash
pip install -r requirements.txt     # pandas, numpy, matplotlib, streamlit
python app.py                       # terminal app
python app.py --gui                 # same as: streamlit run gui.py
python -m unittest discover -s tests -t .
```

The terminal app needs only the standard library plus pandas, numpy and matplotlib.
Streamlit is needed only for the GUI. Currency, limits and warning thresholds live in `core/config.py`.

## Brief → implementation

| Requirement | Where |
|---|---|
| Interactive terminal interface | `cli.py`: banner, numbered menu, guided prompts, status line, `/cancel` at any prompt |
| Defensive input validation | `core/validation.py`: type, range, format, whole-number, 2-decimal and cross-field checks; every prompt loops until valid; all problems are reported together |
| Billing engine | `core/billing.py`: `Decimal` math, percent or flat discount (capped at subtotal), tax on the discounted amount, half-up rounding |
| Local persistence | `core/storage.py`: atomic JSON writes, CSV mirror (`data/bills.csv`), schema check, auto-recovery from missing, empty or corrupt files |
| Record query and search | `core/search.py`: keyword, category, status, date range, amount range, pagination |
| Executive summary | `core/summary.py`: totals, average, median, status breakdown, categories, top items and customers, daily trend, insights |
| Multi-format export | `core/exporter.py`: Markdown, plain-text audit log (with dataset hash), CSV reports, PNG chart |
| Threshold warnings | `core/alerts.py`: overdue, due soon, large bill, high discount, bulk quantity, statistical outlier, zero total |
| GUI | `gui.py`: Streamlit with Dashboard, New bill (live validation and totals), Bills, Warnings, Import, Export |
| Bulk import | `core/importer.py`: format validation and a row-by-row error log |
| Sample data | `data/sample_bills.json` / `.csv` (40 bills incl. edge cases), `data/legacy_import_demo.csv` (deliberately bad rows) |

## Data model notes

- Statuses are stored as **Paid** or **Pending**. **Overdue** is derived: a pending bill past its due date.
- Import CSV columns: `bill_id, customer, bill_date, due_date, status, discount_type, discount_value, tax_rate, notes, item_name, category, quantity, unit_price`.
  Rows sharing a `bill_id` form one bill, and a bill with any invalid row is rejected whole. Exported
  `bill_items_*.csv` files re-import cleanly.
- Dates accept `YYYY-MM-DD` or `DD/MM/YYYY`.

## Suggested demo (5 minutes)

1. `python app.py` shows the branded welcome screen. Choose **11** to load the sample data.
2. **1 New bill**: enter a bad date, quantity `2.5`, price `-4` and a 150% discount; each is caught and re-prompted.
3. **7 Executive summary**, then **8 Warnings**.
4. **0** to exit, relaunch, and **2 View all bills** to show persistence.
5. **9 Export reports** and open the Markdown and chart in `exports/`.
6. **10 Import** the demo file to show the row-by-row error log.
7. `python app.py --gui` for the same features in the browser.

## Layout

```
app.py  cli.py  gui.py
core/   config models billing validation storage search summary alerts exporter importer sample_data
data/   sample_bills.json  sample_bills.csv  legacy_import_demo.csv   (bills.json is created on first run)
tests/  test_core.py  (28 tests, standard library only)
```
