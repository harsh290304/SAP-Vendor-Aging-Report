# Vendor Invoice Aging Analysis Report Using SAP ABAP ALV Grid

## Project Description

This is a conceptual SAP ABAP capstone project that demonstrates the development of a custom ALV (ABAP List Viewer) Grid report for analyzing outstanding vendor invoices based on their aging period. The report is designed for the Finance/Accounts Payable team of an organization using SAP ERP or SAP S/4HANA.

The core idea is to fetch open vendor invoice data from SAP database tables, calculate how many days each invoice has been outstanding, group them into aging buckets (0–30, 31–60, 61–90, and 90+ days), and present the results in an interactive ALV Grid that supports sorting, filtering, subtotals, and Excel export.

---

## Features

- **Flexible Selection Screen** — Filter by Company Code, Vendor Range, Posting Date, and Currency
- **Dynamic Aging Bucket Calculation** — Automatically groups invoices into four aging categories based on the current system date
- **ALV Grid Display** — Interactive table with columns: Vendor Code, Vendor Name, Invoice Number, Invoice/Due Date, Days Outstanding, Amount, Currency, and Aging Bucket
- **Color-Coded Rows** — Critical invoices (90+ days overdue) are highlighted in red for quick identification
- **Summary Totals** — Subtotal rows show total outstanding amount per aging bucket
- **Excel Export** — Built-in ALV toolbar allows one-click export to Microsoft Excel

---

## How It Works

1. The user opens the custom report via transaction **SE38** in SAP GUI
2. The **Selection Screen** appears where the user enters filter criteria (Company Code, Vendor, Date Range)
3. On execution, the ABAP program fetches open vendor invoice records from **BSIK** (Open Vendor Items), joined with **LFA1** (Vendor Master – General) and **LFB1** (Vendor Master – Company Code)
4. For each invoice, the program calculates: `Days Outstanding = Current Date − Invoice Net Due Date`
5. Based on the calculated days, each invoice is assigned to an aging bucket
6. The output is displayed in an **ALV Grid (CL_GUI_ALV_GRID)** with all the relevant columns
7. The user can sort, filter, or export the data using the standard ALV toolbar

---

## Technologies Used

| Technology | Details |
|---|---|
| Language | ABAP (Advanced Business Application Programming) |
| SAP Module | FI – Financial Accounting (Accounts Payable) |
| UI Component | CL_GUI_ALV_GRID (OO-ABAP ALV Grid) |
| Database Tables | BSIK, LFA1, LFB1 |
| Development Tool | SAP GUI – Transaction SE38 |
| Export | Microsoft Excel (via ALV built-in export) |
| Documentation | PDF (Project Report) |
| Version Control | GitHub |

---

## Project Structure

```
## Project Files

- SAP_ABAP_Capstone.pdf → Final project documentation (7 pages)
- README.md → Project description file

---

## Note

> **This is a conceptual SAP ABAP capstone project created for academic submission purposes.**  
> It does not include live ABAP source code or connection to a real SAP system.  
> The project documentation, feature descriptions, screenshots (described), and logic explanations are all original and created to demonstrate understanding of SAP ABAP ALV report development concepts.

---

## Author

- Name:Harsh Kumar Singh
- Roll No: 23053526 
- Course: SAP ABAP Development  
- Institute: Kalinga Institute Of Industrial Technology 
- Submission Year: 2026

---

