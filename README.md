# Givenchy Retail Budgeting with Anaplan

This VISEO internship case study describes the Anaplan model designed for Givenchy retail budgeting and forecasting. It takes store forecasts from Syrus, supports version-aware revisions, and delivers budget exports and margin analysis.

## Forecast workflow

Select a fiscal year and version (Budget, R1 or R2), load year-to-date forecasts, and resolve incoming store codes against the store hierarchy. Planners select the adjustment version and work within its allowed months, using DFE (Deviation Forecast Error) and an override option to review revised projections. Convert local-currency values to EUR, combine revenue and expenses for margin analysis, then select a fiscal year and version for export.

```mermaid
flowchart LR
    Syrus["Syrus forecast file"] --> STG["STG01 flat forecast staging"]
    STG --> DAT["DAT01 monthly store forecast by version"]
    Params["INP02 and SYS settings: year, version and write access"] --> INP["INP04 forecast adjustments"]
    DAT --> INP
    INP --> FX["CALC01 conversion to EUR"]
    Rates["INP03 rates and SYS02 country-currency mapping"] --> FX
    FX --> Export["OUT01 forecast export"]
    Direct["Direct expense staging and expense data"] --> Margin["CALC05 gross margin"]
    FX --> Margin
    Margin --> Ranking["CALC06 store ranking"]
```

## Lists and dimensions

The retail hierarchy groups stores by country and feeds the numbered S3 Syrus store list. The staging lists handle incoming stores and direct expenses; Version Type contains Budget, R1 and R2; Currency and Cegid lists support conversion and code mapping. The main grain is Version Type × S3 Syrus store × Month. Exchange rates use Year × Currency × Version Type, while application settings control display and write access.

## Module catalog

| Layer | Module | Line items and responsibility |
| --- | --- | --- |
| Staging | STG01 Forecast Import | Syrus code, store name, month, value, country, version, old-store mapping, new-store, first-occurrence and delete flags |
| Staging | STG02 Direct Expenses | Store code, version, month, delete flag, product design, packaging, pricing, after-sales service, investment/training and sales promotion |
| Data | DAT01 Forecast Import | Forecast Value by version, store and month |
| Data | DAT02 Direct Expenses | Direct expense categories from staging and Direct Expenses Totals |
| Data | Indirect expense entry | Advertising, overhead and Indirect Expenses Total by version and month. The report repeats the DAT02 Direct Expenses label for this entry. |
| Input | INP01 Store Management | Store name, import year, Syrus code, new-store flag and country mapping |
| Input | INP02 Parameters Selection | Import and export version/year, adjustment version and DFE target percentage |
| Input | INP03 Conversion Rates | Conversion Rates to EUR |
| Input | INP04 Forecast Adjustments | Forecast (LC), DFE %, target-exceeded flag, override flag, new forecast and adjusted forecast (LC) |
| System | SYS01 Time Settings | S1/Q3 and version flags, forecast write access, adjustment year/month and export year |
| System | SYS02 Mapping Country Currency | Currency by country |
| System | SYS03 Version Settings | Import/export version, import year, adjustment version and Budget/R1/R2 flags |
| System | SYS04 App Settings | Budget, R1 and R2 dynamic references |
| System | SYS05 Control Displayed Line Items | Display flag by version and adjustment line item |
| Calculation | CALC01 Forecast Conversion | Initial/adjusted forecast (LC), Syrus/final forecast (EUR), currency and year |
| Calculation | CALC02 DFE Forecast LC | Budget, R1, R2, deviation and DFE percentage. The source repeats R1 labels in this table. |
| Calculation | CALC03 Store Weight | Monthly revenue and store weight |
| Calculation | CALC04 Revenue (All Stores) | Total revenue by version and month |
| Calculation | CALC05 Gross Margin | Revenue and direct/indirect expense inputs for gross-margin computation |
| Calculation | CALC06 Stores Ranking | Gross margin, GM %, revenue, top and bottom stores |
| Output | OUT01 Forecast Export | Cegid and Syrus codes, imported and final forecasts in local currency and EUR |

## Scrum delivery

The report’s 2024 schedule shows Anaplan Level 1, Level 2 and Anaplan Way training April 1–25 and Model Builder certification on April 29. Lot 1 ran April 29–May 12, with development May 3–12. Lot 2 ran May 13–22, with development May 15–22. Both lots went through functional scoping, user stories, model design, and sprint planning. Sprint reviews and production deployment appear in the delivery plan.

**Source:** French internship report, pages 31–33 for delivery, 39–42 for forecast versions and adjustment, 77–89 for lists and model layers, and 105 for export.
