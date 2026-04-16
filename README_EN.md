# Financial Statement Cash Flow Forecast Tool

A Python tool for extracting key financial data from listed companies' financial statements and performing DSR (Debt Service Ratio) calculations and cash flow forecasts.

## Overview

This tool enables:
- Automatic parsing of listed companies' annual/interim financial statement PDF files (10M-100M)
- Extraction of key financial metrics (62 items) from financial statements
- DSR and cash flow forecast calculations
- Generation of standardized Excel analysis reports

## Current Status

For detailed project progress, please see [PROGRESS.md](PROGRESS.md)

### ✅ Completed
- Project requirements and specification document (`input/prompts.txt`)
- Excel output template (`input/output.xlsx`)
- Sample financial statement PDFs (`CMTRAR24.pdf`, `EMTRAR24.pdf`)
- Project documentation (`README_CN.md`, `README_EN.md`, `CLAUDE.md`)

### 🚧 In Development
- [ ] Python project environment setup
- [ ] PDF parsing and OCR functionality
- [ ] Data extraction algorithms
- [ ] Calculation function library
- [ ] Excel output module
- [ ] Command-line interface

## Features (Planned)

- ⏳ Support for both digital PDFs and scanned PDFs (OCR recognition)
- ⏳ Automatic extraction of text and data from tables and images
- ⏳ Intelligent identification of financial statement sections and notes
- ⏳ Traceable data source documentation
- ⏳ Stress testing support (EBITDA discount 10%, interest rate increase 2%)
- ⏳ Command-line interface for easy usage

## Usage

```bash
python cashflow.py -input ./input/financial_statement.pdf
```

Output file will be saved to `./output/financial_statement_cashflow.xlsx`

## Input/Output

### Input
- **Financial Statement PDF**: Annual/interim financial reports published by listed companies
- **Excel Template**: `input/output.xlsx` (containing DSR and CashFlow sheets)

### Output
- **Excel Report**: Fully populated DSR and CashFlow tables
  - 序号: Item number
  - 项目: Calculation item name
  - 数值: Calculated value
  - 数据来源: Data source explanation
  - 备注: Calculation basis and assumptions

## Data Extraction Scope

The tool extracts the following key data from financial statements (62 items total):

### Borrower Information
- Borrower full name
- Total group exposure
- Proposed loan amount (user specified)
- Loan tenor (user specified)

### Debt Analysis
- Long-term term debt and bonds
- Bonds and notes payable
- Short-term/revolving loan limits
- Interest rates for various debt types

### Profitability
- EBITDA
- Sales revenue and growth rate
- Gross profit margin
- Operating expenses
- Tax expense rate
- Dividend payout rate

### Balance Sheet Items
- Debtors and turnover days
- Inventory and turnover days
- Creditors and turnover days
- Capital expenditure (CAPEX)
- Investment activities

### Cash Flow Items
- Investment income
- Dividend received
- Net proceeds of capital issue
- Bond proceeds
- Debt repayment
- Cash balance

## Calculation Principles

### Conservative Principle
- Use shorter time periods
- Use higher turnover days
- Use higher risk provisions

### Data Processing
- Use 3-year weighted average when data is volatile
- Exclude non-recurring items
- Handle cross-page tables uniformly (CONT markers)

### Stress Testing
- EBITDA discount 10%
- Interest rate increase 2%

## Key Calculation Formulas

```
EBITDA = Net Profit + Interest + Tax + Depreciation + Amortization ± Non-recurrent items

Gross Margin = (Revenue - Cost of Goods Sold) / Revenue

Debtors' Turnover Days = (Average Receivables / Revenue) × 365

Inventory Turnover Days = (Average Inventory / Cost of Goods Sold) × 365

Creditors' Turnover Days = (Average Creditors / Cost of Goods Sold) × 365

Weighted Average Interest Rate = Σ(Debt Amount × Rate) / Total Debt
```

## Project Structure

```
cashflow/
├── input/               # Input directory
│   ├── *.pdf           # Financial statement PDF files
│   └── output.xlsx     # Excel output template
├── output/             # Output directory
│   └── *_cashflow.xlsx # Generated analysis reports
├── cashflow.py         # Main program (to be developed)
└── README.md           # Project documentation
```

## Development Plan

- [ ] PDF parsing engine (with OCR support)
- [ ] Markdown conversion module
- [ ] Data extraction algorithms
- [ ] Calculation function library
- [ ] Excel output module
- [ ] Command-line interface

## Tech Stack

- Python 3.x
- PDF Parsing: pdfplumber / PyPDF2
- OCR: pytesseract
- Data Processing: pandas
- Excel Operations: openpyxl
- Table Recognition: camelot

## Important Notes

1. This tool processes financial statements from listed companies, which may vary in format by company
2. All assumptions must have reasonable explanations and supporting documentation
3. Data extraction must reference the note number locations in the financial statements
4. Currency units must remain consistent
5. Audited and unaudited reports must be handled differently

## License

To be determined

## Contact

Please submit an Issue for questions or suggestions.