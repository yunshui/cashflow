# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a financial statement analysis tool (in planning/specification phase) designed to:
1. Extract financial data from PDF statements (annual/interim reports)
2. Process and analyze the data for DSR (Debt Service Ratio) calculations
3. Generate Excel outputs with Cash Flow forecasts

## Project Structure

```
cashflow/
├── input/           # Input directory for source files
│   ├── *.pdf        # Source financial statement PDFs (10M-100M)
│   ├── output.xlsx  # Excel template for DSR and CashFlow sheets
│   └── prompts.txt  # Detailed project specification (Chinese)
└── output/          # Output directory for generated Excel files
```

## Implementation Requirements (from prompts.txt)

### Core Technology
- Python implementation
- PDF to Markdown conversion with OCR support for images/tables
- Command-line interface: `python cashflow.py -input ./input/some_report.pdf`
- Output: `./output/some_report_cashflow.xlsx`

### Data Processing Pipeline
1. **PDF Conversion**: Convert PDF → Markdown with OCR for images and tables
2. **Summary Generation**: Create indexable summary with links to detailed sections
3. **Data Extraction**: Extract specific financial metrics from tables/notes
4. **Calculation**: Apply formulas to generate DSR and Cash Flow forecasts
5. **Output**: Fill Excel template sheets (DSR, CashFlow)

### Key Data Extractions (62 items)

The tool must extract financial metrics including:
- **Borrower Information**: Company name, exposure, loan details
- **Debt Analysis**: Term debt, bonds, revolving loans, interest rates
- **Profitability**: EBITDA, sales, gross margin, operating expenses
- **Balance Sheet Items**: Debtors, inventory, creditors, CAPEX
- **Cash Flow**: Investments, dividends, capital issues, bond issues
- **Financial Ratios**: Turnover days, growth rates, payout rates

### Important Calculation Rules

1. **Conservative Principle**: Use shorter time periods, higher turnover days, higher risk provisions
2. **3-Year Averages**: Use weighted 3-year averages when data is volatile
3. **Non-Recurring Items**: Exclude one-time items from forecasts
4. **Stress Testing**: EBITDA discount 10%, interest rate increase 2%
5. **Cross-Page Data**: Handle multi-page tables with "CONT" markers
6. **Debt Classification**: Separate >1 year vs. within 12 months

### Excel Template Structure

The `output.xlsx` template contains:
- **DSR sheet**: Columns for 序号, 项目, 数值, 数据来源, 备注
- **CashFlow sheet**: Similar structure, can reference DR sheet calculations

Each row requires:
- **数值**: Calculated value
- **数据来源**: Explanation of data source (with note references)
- **备注**: Assumptions and calculation basis

## Development Guidelines

When implementing this tool:

1. **PDF Parsing Strategy**:
   - Handle both digital PDFs and scanned documents (OCR required)
   - Parse tables to Markdown format for calculation
   - Track page numbers/section references for source attribution

2. **Data Validation**:
   - Cross-reference values across balance sheet, income statement, and cash flow statement
   - Check for currency consistency
   - Verify audited vs. unaudited status

3. **Formula References** (from prompts.txt):
   - EBITDA = NP + interest + tax + depreciation + amortization ± non-recurrent items
   - Gross Margin = (Revenue - COGS) / Revenue
   - Debtors' Turnover Days = (Average Receivables / Revenue) × 365
   - Inventory Turnover Days = (Average Inventory / COGS) × 365
   - Creditors' Turnover Days = (Average Creditors / COGS) × 365
   - Weighted Avg Interest Rate = Σ(Debt Amount × Rate) / Total Debt

4. **User Inputs Required** (not extracted from PDF):
   - Propose loan amount
   - Loan tenor
   - OIC (Client Officer name)
   - CA (Credit Approver name)

## Future Development Notes

This project is currently in specification phase. No implementation exists yet. The next steps would typically involve:
1. Setting up Python environment with dependencies (PyPDF2, pdfplumber, OCR libraries like pytesseract, pandas, openpyxl)
2. Implementing PDF parsing with OCR
3. Building the data extraction pipeline
4. Creating calculation functions
5. Writing the command-line interface