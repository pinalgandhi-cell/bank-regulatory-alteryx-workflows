# Bank Regulatory Reporting — Alteryx Workflow Inventory

## Overview

This repository contains **example Alteryx workflows (.yxmd)** representing common regulatory reports that a bank must submit to regulators (e.g. OCC, Federal Reserve, FDIC, SEC, FinCEN). These serve as reference implementations for a planned migration of ~200 production workflows to a new platform.

## Workflow Inventory

| # | Workflow File | Regulation | Regulator | Frequency | Description |
|---|--------------|------------|-----------|-----------|-------------|
| 1 | `FR_Y9C_Consolidated_Report.yxmd` | FR Y-9C | Federal Reserve | Quarterly | Consolidated Financial Statements for BHCs |
| 2 | `Call_Report_FFIEC031.yxmd` | FFIEC 031 | FDIC/OCC | Quarterly | Call Report — Consolidated Report of Condition and Income |
| 3 | `SAR_Filing_Preparation.yxmd` | BSA/AML | FinCEN | Event-driven | Suspicious Activity Report data preparation and validation |
| 4 | `CCAR_Stress_Testing.yxmd` | CCAR/DFAST | Federal Reserve | Annual | Comprehensive Capital Analysis and Review — stress test scenarios |
| 5 | `LCR_Daily_Calculation.yxmd` | LCR | OCC/Fed | Daily | Liquidity Coverage Ratio daily computation |
| 6 | `HMDA_LAR_Submission.yxmd` | HMDA (Reg C) | CFPB | Annual | Home Mortgage Disclosure Act — Loan Application Register |

## Directory Structure

```
├── README.md
├── workflows/
│   ├── FR_Y9C_Consolidated_Report.yxmd
│   ├── Call_Report_FFIEC031.yxmd
│   ├── SAR_Filing_Preparation.yxmd
│   ├── CCAR_Stress_Testing.yxmd
│   ├── LCR_Daily_Calculation.yxmd
│   └── HMDA_LAR_Submission.yxmd
├── macros/
│   └── Shared_Validation_Macro.yxmc
├── data_connections/
│   └── connection_aliases.xml
└── docs/
    └── migration_plan.md
```

## Compliance Notes

- All workflows include **data quality checks** and **edit validation rules** mandated by regulators.
- Audit trail logging is embedded in each workflow via the `AuditLog_Write` macro.
- Outputs conform to regulator-specified file formats (XML, fixed-width, pipe-delimited as required).
- PII fields are masked in all sample data; production workflows connect to secured data sources via Alteryx Gallery connection aliases.

## Migration Context

These ~200 workflows are candidates for migration. This repo captures the **as-is** state to support:
1. Workflow complexity analysis
2. Dependency mapping (shared macros, DB connections, scheduling)
3. Platform evaluation criteria
4. Regression test case definition

## Workflow Metadata Tags

Each workflow XML includes `<MetaInfo>` tags with:
- `Regulator` — target regulatory body
- `Frequency` — submission cadence
- `RiskTier` — criticality (Tier1 = must-not-fail)
- `DataSources` — upstream systems
- `LastValidated` — date of last compliance review
