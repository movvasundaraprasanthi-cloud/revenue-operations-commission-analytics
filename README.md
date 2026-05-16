# Revenue Operations Commission Analytics

    **6-second recruiter summary:** Revenue operations analytics project reconciling POS transactions, sales hierarchy, quota attainment, commission calculations, disputes, and executive-ready sales performance exports.

    ## Business Problem
    Organizations need reliable analytics that connect operational activity, data quality, exceptions, and stakeholder-ready KPIs. This project simulates Sales operations / commissions / quota / POS validation using realistic synthetic data and production-style analytics assets.

    ## Business Impact
    - Reconciled POS sales to quota plans with exception tracking.
    - Flagged duplicate and unmapped transactions before commission payout.
    - Produced rep, region, and executive performance exports.

    ## Architecture
    ```text
    data/raw -> Python validation and analysis -> data/processed -> data/exports -> BI dashboard / stakeholder report
                 SQL scripts document warehouse transformations, validation rules, window functions, and KPI logic
    ```

    ## Tools Used
    SQL, Python, pandas, NumPy, pytest, Excel-ready CSVs, Power BI/Tableau-ready exports, Markdown documentation.

    ## Dataset
    All datasets are synthetic and safe for public GitHub. No PHI, patient names, SSNs, DOBs, or private data are included.

    Source tables:
    - `pos_transactions.csv`
- `sales_reps.csv`
- `territory_mapping.csv`
- `quota_plan.csv`
- `commission_disputes.csv`

    ## KPIs
    - Quota attainment
- Commission payout
- Duplicate transaction count
- Missing territory count
- Dispute rate
- Revenue variance

    ## Business Insights
    - Exceptions are concentrated in specific operational segments, which enables targeted remediation instead of broad manual review.
    - SLA and quality metrics are more actionable when segmented by owner, product, provider, territory, client, or source system.
    - Reconciliation and duplicate detection reduce downstream reporting risk before executive dashboards are published.
    - BI-ready exports let analysts move quickly from validated data to stakeholder-facing dashboards.

    ## Dashboard Screenshots
    Add Power BI or Tableau screenshots to `dashboards/screenshots/`.

    ## Repository Structure
    ```text
    README.md
    data/raw
    data/processed
    data/exports
    sql
    src
    notebooks
    dashboards
    docs
    tests
    reports
    ```

    ## How to Run
    ```bash
    pip install -r requirements.txt
    python src/build_outputs.py
    python -m pytest
    ```

    ## Recruiter Keywords
    Revenue Operations, commission analytics, quota management, POS validation, Excel, VLOOKUP/XLOOKUP, SQL, Tableau, data validation, reconciliation

    ## Resume Bullet Points
    - Built a production-style Sales operations / commissions / quota / POS validation analytics project using SQL, Python, pandas, automated validation checks, and BI-ready exports.
    - Developed SQL logic with joins, CTEs, window functions, aggregations, validation rules, exception tracking, and KPI reporting.
    - Automated data quality checks and stakeholder exports with pandas, including processed analytical details and executive KPI summaries.
    - Documented business requirements, KPI definitions, data dictionary, assumptions, validation checklist, dashboard plan, and stakeholder summary.

    ## Interview Talking Points
    - How commission rates and accelerators were modeled.
- How POS exceptions are reconciled.
- How territory mapping supports quota reporting.
- How duplicate transactions affect payout risk.
- How outputs support Excel and BI workflows.
