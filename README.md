# PRISM Data Analytics — Public Release Distribution

This repository hosts official release binaries, manifests, and auto-updater packages for **PRISM Data Analytics**.

### Latest Release: `v1.2.0`

#### 🚀 What's New & Verified in v1.2.0
- **Interactive SQL Studio & Terminal**: Full read-only SQL workbench supporting CTEs (`WITH` clauses), window functions (`ROW_NUMBER`, `RANK`, `SUM() OVER ()`), complex multi-table subqueries, and instant 1-click visualizer export with CSV download.
- **1-Click Blank Column Removal**: Automated scanner detects 100% empty/whitespace columns and drops them via UI scan modal, dedicated column manager, or plain English commands (`"remove blank columns"`).
- **Excel Formula Equivalence (XLOOKUP & IFS)**: Vectorized execution of `XLOOKUP`, `VLOOKUP`, `SUMIFS`, and `COUNTIFS` without complex syntax, accessible via formula input or plain English intent.
- **Case-Preserving Text Replacement**: Exact case-preserving string and numeric value replacement across columns (`"replace 'Pending' with 'Approved' in status"`).
- **Python IPC Bridge Optimization**: Direct environment detection ensuring reliable vectorized Pandas execution on Windows Python 3.14+ with seamless SQLite in-memory fallback.
- **Executive Presentation & Slide Deck Studio**: Auto-generates editable 16:9 board-ready slide decks directly from loaded dataset insights with custom template themes.
- **Enhanced Data Imputation & Wrangling**: Point-and-click Mean, Median, Mode, and Zero imputation for numeric and categorical missing values without complex SQL/DAX.
- **100% Deterministic Mathematical Accuracy**: Zero LLM hallucinations; all calculations are computed deterministically via SQLite and Pandas engines.
- **1-Click Local LLM & Privacy**: Zero cloud data egress. Local `qwen2.5-coder:7b` boots and connects silently with instant deterministic fallback.
- **Full Legal Transparency & Zero Blank-Screen Architecture**: Full React ErrorBoundary wrappers and complete 18-section EULA/Privacy Policy.
