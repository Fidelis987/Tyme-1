# Tyme-1 — Inventory Data Processing

Documentation of the workflow used to populate an Excel inventory template with laptop data extracted from a Rayda delivery waybill.

## Contents

- **Inventory_Process_Documentation.ipynb** — Jupyter notebook with the step-by-step Python (openpyxl) process: load template, populate entries, set purchase date, build unique identifiers, auto-fit, and save.
- **Inventory_Process_Report.html** — Rendered HTML version of the notebook for easy viewing without Jupyter.

## Summary of the Workflow

1. Extract serial numbers and item details from the Rayda waybill.
2. Load the target Excel inventory template.
3. Populate rows for each item with: status, description, brand, model, serial number, unique identifier, location, supplier.
4. Set the purchase date.
5. Remove sample/template rows.
6. Generate Unique Identifier values (`Description-SerialNo`).
7. Auto-fit columns and rows.
8. Save and verify.

## Inventory Recorded

| Item | Quantity |
|------|----------|
| Dell Pro 14 (Ultra 5, 16GB / 512GB) | 24 |
| Dell Latitude 5450 (Ultra 5, 16GB / 512GB) | 36 |
| **Total** | **60** |

- Supplier: Rayda
- Purchase date: 27/04/2026
- Status: In-service
- Location: Assigned

## Requirements

- Python 3.x
- `openpyxl`

```bash
pip install openpyxl
```

## Notes

The source Excel file (`Book1212.xlsx`) is intentionally excluded from the repository via `.gitignore`.
