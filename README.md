 """# Auto Loan Securitisation Risk Analytics
## Power BI & Analysis Services Tabular Model Design + DAX Measures Library
### Dual Framework Deployment: RBI (IRACP/SMA/NPA) & IFRS 9 (Ind AS 109 / ECL)

---

## 📌 Project Overview

This repository contains the complete enterprise data model architecture, entity-relationship specifications, and an advanced DAX (Data Analysis Expressions) measure library for **Auto Loan Securitisation Risk Analytics**. 

The implementation handles the structural and mathematical complexities of asset-backed securitisation (ABS) shelves, explicitly engineering a **dual-framework analytics solution** that balances:
1. **Regulatory Compliance (RBI IRACP Norms):** Rule-based classification utilizing Days Past Due (DPD) buckets, Special Mention Account (SMA) tiers, and Non-Performing Asset (NPA) minimum provisioning standards.
2. **Accounting Standards (IFRS 9 / Ind AS 109):** Forward-looking, credit-risk-driven classification utilizing 3-Stage migration, Probability of Default (PD), Loss Given Default (LGD), and Exposure at Default (EAD) tracking to compute Expected Credit Loss (ECL).

By reconciling these frameworks side-by-side, the model isolates the **"Provisioning Gap"**, providing investors, risk managers, and auditors with immediate clarity regarding portfolio asset quality, credit cushions, and capital adequacy sensitivities.

---

## 📊 0. Data Grounding & Granularity

The model is structured directly around four core data structures tracking a securitisation pool (e.g., Close-out pool `ZAAUTO2024-1`). The framework scales automatically to multi-pool shelves and multiple vintages without schema modifications.

| Source Asset / File | Fact / Dimension | Granular Reporting Grain | Core Analytical Fields & Parameters |
| :--- | :--- | :--- | :--- |
| `auto_loan_securitisation_data.csv` | `FactLoanSnapshot` | 1 Row per Loan Contract (As of latest monthly cut-off) | `LoanID`, `PoolID`, `IFRS9_Stage` (1/2/3), `PD_Estimate`, `LGD_Estimate`, `EAD`, `ECL_Provision`, `CIBIL_Score_*`, `LTV_*`, `DTI_Ratio` |
| `dpd_snapshot_history.csv` | `FactDPDHistory` | 1 Row per Loan Contract per Historical Month | `SnapshotDate`, `DPD_Bucket`, `RBI_SMA_Class` (Standard, SMA-0, SMA-1, SMA-2, NPA), `RollFlag`, `TransitionType`, `WriteOffFlag` |
| `dynamic_loss_monthly.csv` | `FactDynamicLossMonthly`| 1 Row per Pool ID per Reporting Calendar Month | `NewDefaults`, `GrossLoss`, `NetLoss`, `SMM`, `CPR_Annualised`, `CollectionEfficiency`, `ExcessSpread_Monthly` |
| `static_pool_vintage_data.csv` | `FactStaticPoolVintage` | 1 Row per Origination Cohort per Month-on-Book (MoB) | `VintageID` (e.g., `2021-Q1`), `MonthsOnBook`, `CumulativeNetLossRate`, `MarginalLossRate`, `PoolFactor` |

---

## 🏗️ 1. Star Schema & Tabular Model Architecture

The data architecture enforces strict dimensional modeling principles to ensure optimal memory consumption and query performance under VertiPaq compression. 

### 1.1 Model Topology
- **Fact Tables:** Stored in optimized import mode. For heavy transactional tracking, `FactDPDHistory` and `FactDynamicLossMonthly` can be configured with **Incremental Refresh** driven by `SnapshotDate`/`ReportingDate`.
- **Dimension Tables:** Standardize slicing attributes across geography, servicers, origination channels, and time.
- **Disconnected Reference Bridges:** Specialized static tables facilitating sorting, label projection, and framework divergence cross-checking without creating circular granularity risks.

### 1.2 Entity-Relationship Diagram (ERD)
