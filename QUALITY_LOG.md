
# Jara Logistics — Data Quality & Reconciliation Log (`QUALITY_LOG.md`)

**Project:** Partner Fleet Cost Reconciliation (`my_dbt_project`)  
**Stack:** PostgreSQL (Neon), MongoDB, dbt Core (`1.13.0-b1`), GitHub  
**Verified Partner Rate:** `NGN 220.00 / km` | **Recommended Nov 2025 Partner Payout:** **`NGN 1,915,320.00`**

---

## 1. Summary of Data Quality Defects & Pipeline Resolutions

| Defect ID | Source Table | Issue Discovered | Quantified Scope | Engineering Rule Applied (`stg_*` / `mart_*`) | Financial & Analytical Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DQ-01** | `raw.deliveries` | **Exact Duplicate Delivery Records:** Repeated delivery events with identical `delivery_id`, `customer_id`, `rider_id`, and `created_at`. | **9 duplicate rows** overall (`NGN 20,485.44` gross fees); **2 duplicate rows** in Nov 2025 (`NGN 4,956.25`). | Deterministic `ROW_NUMBER()` partition in `stg_deliveries` flagging `is_duplicate = true` for `rank > 1`; downstream models filter `WHERE NOT is_duplicate`. | Eliminates double-counting of trip counts and partner mileage without mutating `raw` source records. |
| **DQ-02** | `raw.deliveries` | **Inconsistent Status Casing & Synonyms:** Completed orders logged across `'delivered'`, `'Delivered'`, and `'completed'`. | `2,844` `'delivered'`, `12` `'Delivered'`, `31` `'completed'` rows across dataset. | Standardized in `stg_deliveries` via `LOWER(TRIM(status)) IN ('delivered', 'completed') -> 'delivered'`. | Prevents valid completed partner trips from being excluded and underpaying riders. |
| **DQ-03** | `raw.deliveries` / `raw.riders` | **Orphan Foreign Keys (`rider_id = 9999`):** Deliveries assigned to sentinel `rider_id = 9999`, absent from `raw.riders` (34 active riders). | **4 deliveries** (`1` `own` fleet = `NGN 964.21`; `3` `partner` fleet = `NGN 6,256.72`). | `LEFT JOIN` to `stg_riders` with `COALESCE(r.fleet, d.raw_delivery_fleet, 'unknown')`; dbt `relationships` test set to `WARN`. | Preserves valid partner revenue/mileage while surfacing referential integrity gaps in CI logs. |
| **DQ-04** | `raw.deliveries` | **100x Distance Telemetry Scaling Anomaly:** Extreme trip distances (`>= 100 km`) isolated to partner deliveries in ISO week `2025-11-17`. | **107 extreme trips** (`933,799.10 km` weekly partner distance; `75` delivered trips inflating Nov mileage). | Flagged via `is_extreme_distance` (`distance_km >= 100`); normalized `100x` outlier distances (`/ 100`) in reconciliation logic. | Explains Finance's erroneous **`NGN 127,983,042`** invoice (`581,741.10 km × NGN 220`) and corrects Nov payout to **`NGN 1,915,320.00`** (`8,706.00 km` across `380` trips). |
| **DQ-05** | `mongodb.support_tickets` | **Cross-Source Grain Mismatch:** Unstructured ticket documents vs. relational trip-level delivery records. | **467 tickets** total; **108 tickets** in week `2025-11-10` (`53` high-priority, `49` escalated — ~3.5x baseline). | Pre-aggregated by ISO week and category (`raw.support_tickets_weekly`) and joined at `(delivery_week)` grain in `mart_fleet_reconciliation`. | Confirms Operations' timeline: support surge (`2025-11-10`) immediately preceded the distance anomaly (`2025-11-17`), normalizing by `2025-11-24`. |

---

## 2. Bank Baseline Reconciliation Proof 

Before calculating November, the cleaned staging logic was validated against Jara's confirmed bank payouts at `NGN 220/km`:

* **October 2025:** `393` deduplicated delivered partner trips = `3,514.30 km × NGN 220` = **`NGN 773,146.00`** *(Exact bank match)*
* **December 2025:** `397` deduplicated delivered partner trips = `3,526.60 km × NGN 220` = **`NGN 775,852.00`** *(Exact bank match)*

## Bank & November Payout Summary (`NGN 220 / km`)
- **October 2025:** `3,514.30 km × 220 = NGN 773,146` (matches bank settlement)
- **November 2025:** `8,706.00 km` (normalized delivered km) `× 220 = NGN 1,915,320`
- **December 2025:** `3,526.60 km × 220 = NGN 775,852` (matches bank settlement)

---

## 3. Automated dbt Test Coverage (`PASS=14, WARN=1, ERROR=0`)

* **Schema & Integrity Tests (`14`):** `unique` and `not_null` constraints on primary keys (`customer_id`, `rider_id`, `delivery_id`) and mart dimensions (`delivery_week`, `pickup_city`, `fleet_type`, `total_deliveries`), `accepted_values` on `fleet` (`own`, `partner`, `unknown`), and `relationships` foreign-key checks (`WARN 4` on `rider_id = 9999`).
* **Singular Financial Reconciliation Test (`1`):** `tests/assert_oct_dec_bank_reconciliation.sql` asserts `0` variance against October (`NGN 773,146`) and December (`NGN 775,852`) bank settlements on every `dbt test` run.

---

## 4. Recommended Engineering & Governance Guardrails

1. **Ingestion Validation:** Reject or quarantine incoming trip telemetry where `distance_km >= 100` (or `<= 0`) pending dispatch verification before billing aggregation.
2. **Master Data Enforcement:** Block sentinel IDs (`9999`) at order capture by enforcing active `rider_id` foreign-key lookup against the rider master service.
3. **CI/CD Gate:** Require `dbt test` (including `assert_oct_dec_bank_reconciliation`) to pass prior to Finance payout exports.
4. ** Continuous Integration (CI), Continuous Deployment / Delivery (CD). A CI/CD gate means requiring our automated dbt checks—especially the October and December bank reconciliation test—to pass before new transformations or payout figures are approved for Finance.

