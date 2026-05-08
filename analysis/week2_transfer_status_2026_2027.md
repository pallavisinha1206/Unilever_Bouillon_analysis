# Week 2 — SKU-level transfer status (2025 to 2027)

**Source:** `Bouillon 2026 & 2027 Volume - 4.28.2026.xlsx`, `data/sku_master.csv`  
**Method:** Tonnes = yearly cases x `Tonnes/CS`; aggregated by `Product DU` and `Sourcing Unit` (Lerma, Indy). 2025 uses `total_tonnes_2025` from `sku_master.csv`.

---

## S1 pool summary — 2025, 2026, 2027 (one table)

**Category:** 2 lb Large Granulated + 15.9 oz Small Granulated — **Lerma and Indy only** (rows where `technology_detailed` + `size` match: Large Granulated & 2lb, or Small Granulated & 15.9oz). Includes **US Retail + UI** (and any other OpCo rows in the files) for those formats at those two sites.

| Category | 2025 Cases | 2025 t | 2026 Cases | 2026 t | 2027 Cases | 2027 t |
|---|---:|---:|---:|---:|---:|---:|
| Already at Indy | 657,942 | 4,445 | 2,055,514 | 11,168 | 2,059,816 | 11,191 |
| Still at Lerma | 818,552 | 8,044 | 753,792 | 4,103 | 757,561 | 4,124 |
| **S1 total pool (Lerma + Indy in S1 formats)** | **1,476,494** | **12,488** | **2,809,306** | **15,271** | **2,817,377** | **15,315** |

**Sources & rounding**

- **2025 cases & tonnes (first two data columns):** `analysis/week2_scenario1.md` §2 — FY 2025 partition (`data/monthly_volume.csv` / `sku_master.csv` narrative). Tonnes shown as **12,488 t** in that deck (cases **1,476,494** = Indy + Lerma).
- **2026–27:** `Bouillon 2026 & 2027 Volume - 4.28.2026.xlsx` — columns **Total 26** / **Total 27** (cases) × **`Tonnes/CS`**, summed by **Lerma** vs **Indy** with the same format filter. Values rounded to **whole cases** and **whole tonnes** for the table.

**Read:** 2026–27 **cases** totals are much larger than the 2025 FY partition because the **workbook plan** allocates **very high Indy case volumes** for the same S1 formats; **tonnes** follow from cases × `Tonnes/CS`. Use **2025** for **historical FY shape**; use **2026–27** for **Unilever plan-year stress** — not as a like-for-like continuation of the same case definition without a workbook walkthrough.

---

## 2025, 2026, 2027 snapshot (all years combined)

| Lerma DU | Indy DU | Year | Lerma t | Indy t | Total t | % Indy | Status |
|---:|---:|---:|---:|---:|---:|---:|---|
| 69559815 | 64786716 | 2025 | 5,449.4 | 952.1 | 6,401.5 | 14.9% | EARLY |
|  |  | 2026 | 3,964.0 | 3,770.3 | 7,734.3 | 48.7% | Partial |
|  |  | 2027 | 3,983.8 | 3,789.2 | 7,773.0 | 48.7% | Partial |
| 69559816 | 64784933 | 2025 | 1,181.8 | 1,212.8 | 2,394.6 | 50.6% | Partial |
|  |  | 2026 | 0.0 | 2,535.3 | 2,535.3 | 100.0% | Done at Indy |
|  |  | 2027 | 0.0 | 2,522.7 | 2,522.7 | 100.0% | Done at Indy |
| 69664938 | 64786714 | 2025 | 1,003.2 | 586.6 | 1,589.8 | 36.9% | Partial |
|  |  | 2026 | 0.0 | 1,348.5 | 1,348.5 | 100.0% | Done at Indy |
|  |  | 2027 | 0.0 | 1,355.3 | 1,355.3 | 100.0% | Done at Indy |
| 64321451 | 64786715 | 2025 | 52.3 | 1,237.3 | 1,289.5 | 95.9% | Nearly done |
|  |  | 2026 | 139.0 | 2,802.1 | 2,941.1 | 95.3% | Nearly done |
|  |  | 2027 | 139.7 | 2,816.2 | 2,955.8 | 95.3% | Nearly done |
| 64316829 | 64784932 | 2025 | 263.0 | 294.5 | 557.5 | 52.8% | Partial |
|  |  | 2026 | 0.0 | 441.6 | 441.6 | 100.0% | Done at Indy |
|  |  | 2027 | 0.0 | 439.4 | 439.4 | 100.0% | Done at Indy |
| 69664935 | 64784931 | 2025 | 91.8 | 159.3 | 251.0 | 63.4% | Partial |
|  |  | 2026 | 0.0 | 266.0 | 266.0 | 100.0% | Done at Indy |
|  |  | 2027 | 0.0 | 264.6 | 264.6 | 100.0% | Done at Indy |

---

## 1. SKU-level transfer status 2025

| SKU | Lerma DU | Indy DU | Lerma t | Indy t | Total t | % Indy | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| KNR MEX BOUIL CHK 6 2 LB | 69559815 | 64786716 | 5,449 | 952 | 6,401 | **14.9%** | **EARLY — biggest lever** |
| KNR MEX BOUIL CHK 12/15.9 OZ | 69559816 | 64784933 | 1,182 | 1,213 | 2,395 | 50.6% | Partial |
| KNR MEX BOUIL Beef 6 2 LB | 69664938 | 64786714 | 1,003 | 587 | 1,590 | 36.9% | Partial |
| KNR MEX BOL TOM/CHK 6 2 LB | 64321451 | 64786715 | 52 | 1,237 | 1,290 | **95.9%** | Nearly done |
| KNORR BOUIL TOM/CHK 12/15.9 OZ | 64316829 | 64784932 | 263 | 295 | 558 | 52.8% | Partial |
| KNR MEX BOUIL BEEF 12 15.9z | 69664935 | 64784931 | 92 | 159 | 251 | 63.4% | Partial |
| 3 small UI/trace SKUs | Multiple | Multiple | 2 | 2 | 5 | ~60% | Trace |

**Key read:** the top 3 SKUs account for 83% of the S1 pool by tonnes. The flagship CHK 6 2 LB alone is 51% of the total S1 pool and is the least migrated (15% at Indy).

----------------


## 2026 transfer status

| SKU | Lerma DU | Indy DU | Lerma t (2026) | Indy t (2026) | Total t (2026) | % Indy (2026) | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| KNR MEX BOUIL CHK 6 2 LB | 69559815 | 64786716 | 3,964.0 | 3,770.3 | 7,734.3 | 48.7% | Partial (largest remaining lever) |
| KNR MEX BOUIL CHK 12/15.9 OZ | 69559816 | 64784933 | 0.0 | 2,535.3 | 2,535.3 | 100.0% | Done at Indy |
| KNR MEX BOUIL Beef 6 2 LB | 69664938 | 64786714 | 0.0 | 1,348.5 | 1,348.5 | 100.0% | Done at Indy |
| KNR MEX BOL TOM/CHK 6 2 LB | 64321451 | 64786715 | 139.0 | 2,802.1 | 2,941.1 | 95.3% | Nearly done |
| KNORR BOUIL TOM/CHK 12/15.9 OZ | 64316829 | 64784932 | 0.0 | 441.6 | 441.6 | 100.0% | Done at Indy |
| KNR MEX BOUIL BEEF 12 15.9z | 69664935 | 64784931 | 0.0 | 266.0 | 266.0 | 100.0% | Done at Indy |

---

## 2027 transfer status

| SKU | Lerma DU | Indy DU | Lerma t (2027) | Indy t (2027) | Total t (2027) | % Indy (2027) | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| KNR MEX BOUIL CHK 6 2 LB | 69559815 | 64786716 | 3,983.8 | 3,789.2 | 7,773.0 | 48.7% | Partial (still primary gap) |
| KNR MEX BOUIL CHK 12/15.9 OZ | 69559816 | 64784933 | 0.0 | 2,522.7 | 2,522.7 | 100.0% | Done at Indy |
| KNR MEX BOUIL Beef 6 2 LB | 69664938 | 64786714 | 0.0 | 1,355.3 | 1,355.3 | 100.0% | Done at Indy |
| KNR MEX BOL TOM/CHK 6 2 LB | 64321451 | 64786715 | 139.7 | 2,816.2 | 2,955.8 | 95.3% | Nearly done |
| KNORR BOUIL TOM/CHK 12/15.9 OZ | 64316829 | 64784932 | 0.0 | 439.4 | 439.4 | 100.0% | Done at Indy |
| KNR MEX BOUIL BEEF 12 15.9z | 69664935 | 64784931 | 0.0 | 264.6 | 264.6 | 100.0% | Done at Indy |

---

## Readout

- The transfer plan remains concentrated in one unresolved SKU: `KNR MEX BOUIL CHK 6 2 LB` (~49% at Indy in both 2026 and 2027).
- Five of six S1 SKUs are effectively complete or near-complete at Indy by 2026, and this holds in 2027.
- The `TOM/CHK 6 2 LB` SKU remains the only other material residue at Lerma (~140 t/yr).


## 2025-2027 transfer comparison

| SKU | Lerma DU | Indy DU | % Lerma (2025) | % Indy (2025) | % Lerma (2026) | % Indy (2026) | % Lerma (2027) | % Indy (2027) | Lerma t (2025→2027) | Indy t (2025→2027) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| KNR MEX BOUIL CHK 6 2 LB | 69559815 | 64786716 | 85.1% | 14.9% | 51.3% | 48.7% | 51.3% | 48.7% | 5,449.4 -> 3,983.8 | 952.1 -> 3,789.2 |
| KNR MEX BOUIL CHK 12/15.9 OZ | 69559816 | 64784933 | 49.4% | 50.6% | 0.0% | 100.0% | 0.0% | 100.0% | 1,181.8 -> 0.0 | 1,212.8 -> 2,522.7 |
| KNR MEX BOUIL Beef 6 2 LB | 69664938 | 64786714 | 63.1% | 36.9% | 0.0% | 100.0% | 0.0% | 100.0% | 1,003.2 -> 0.0 | 586.6 -> 1,355.3 |
| KNR MEX BOL TOM/CHK 6 2 LB | 64321451 | 64786715 | 4.1% | 95.9% | 4.7% | 95.3% | 4.7% | 95.3% | 52.3 -> 139.7 | 1,237.3 -> 2,816.2 |
| KNORR BOUIL TOM/CHK 12/15.9 OZ | 64316829 | 64784932 | 47.2% | 52.8% | 0.0% | 100.0% | 0.0% | 100.0% | 263.0 -> 0.0 | 294.5 -> 439.4 |
| KNR MEX BOUIL BEEF 12 15.9z | 69664935 | 64784931 | 36.6% | 63.4% | 0.0% | 100.0% | 0.0% | 100.0% | 91.8 -> 0.0 | 159.3 -> 264.6 |

---



## 2026 Unilever vs H2 2025 annualized

| Metric | 2026 Unilever t/yr | H2 2025 annualized t/yr | % difference vs H2 annualized |
|---|---:|---:|---:|
| Indy S1 run rate | 11,163.9 | 7,475 | +49.3% |
| Lerma S1 remaining | 4,103.0 | 3,684 | +11.4% |
| Flagship CHK 6 2 LB at Lerma | 3,964.0 | 2,834 | +39.9% |
| All other S1 SKUs at Lerma | 139.0 | ~850 | ~-83.6% |

**2026 plan column:** `Bouillon 2026 & 2027 Volume - 4.28.2026.xlsx` — 2026 totals (cases × `Tonnes/CS`) summed for Lerma or Indy by SKU.

**H2 annualized column:** `analysis/week2_scenario1.md` — proxy from `data/monthly_volume.csv` (H2 2025 × 2 to annualize). Rounded where the source uses round numbers.

**Read:** The workbook’s 2026 plan shows higher Indy S1 and more tonnes still at Lerma than the H2-2025-annualized snapshot; the gap is driven mainly by CHK 6 2 LB at Lerma (plan vs velocity proxy). “All other S1 at Lerma” is much lower in the 2026 plan (~139 t) than under H2 annualization (~850 t), consistent with the plan clearing most non-flagship Lerma volume by 2026.

---

## OEE sensitivity — fixed `C100` = 7,475 t/yr (H2 annualized Indy reference)

**Assumptions (same framing as `analysis/week2_scenario1.md`):**

- Reference **current Indy run rate:** `7,475 t/yr` (H2 2025 annualized).
- **Without extra shift:** `C100_current = 7,475 t/yr` at 100% OEE (fixed business input).
- **With extra shift:** `C100_shift = 7,475 × (160/120) = 9,967 t/yr` at 100% OEE.
- **Headroom** = capacity at that OEE minus `7,475 t/yr`.
- **Targets:** base S1 `8,044 t/yr` (Lerma FY 2025 pool); full S1 `10,309 t/yr` (`7,475 + 2,834` CHK 6 residual).

| OEE | No shift capacity (t/yr) | No shift headroom (t/yr) | No shift: 8,044 / 10,309 | Extra shift capacity (t/yr) | Extra shift headroom (t/yr) | Extra shift: 8,044 / 10,309 |
|---:|---:|---:|---|---:|---:|---|
| 40% | 2,990 | -4,485 | No / No | 3,987 | -3,488 | No / No |
| 45% | 3,364 | -4,111 | No / No | 4,485 | -2,990 | No / No |
| 50% | 3,738 | -3,738 | No / No | 4,983 | -2,492 | No / No |
| 55% | 4,111 | -3,364 | No / No | 5,482 | -1,993 | No / No |
| 60% | 4,485 | -2,990 | No / No | 5,980 | -1,495 | No / No |
| 65% | 4,859 | -2,616 | No / No | 6,478 | -997 | No / No |
| 70% | 5,232 | -2,242 | No / No | 6,977 | -498 | No / No |
| 75% | 5,606 | -1,869 | No / No | 7,475 | 0 | No / No |
| 80% | 5,980 | -1,495 | No / No | 7,973 | 498 | No / No |
| 85% | 6,354 | -1,121 | No / No | 8,472 | 997 | Yes / No |
| 90% | 6,728 | -748 | No / No | 8,970 | 1,495 | Yes / No |
| 95% | 7,101 | -374 | No / No | 9,468 | 1,993 | Yes / No |
| 100% | 7,475 | 0 | No / No | 9,967 | 2,492 | Yes / No |

**Break-even OEE (fixed `C100` = 7,475):**

- No extra shift (`7,475 t/yr` @ 100%): base S1 ~107.6%, full S1 ~137.9% (not feasible).
- With extra shift (`9,967 t/yr` @ 100%): base S1 ~80.7%, full S1 ~103.4% (full S1 not feasible).

---

## OEE sensitivity — fixed `C100` = 11,163.9 t/yr (2026 plan nameplate at Indy S1)

**Shared assumptions (both tables below):**

- **`C100`** is set to **11,163.9 t/yr** at 100% OEE — the **2026 plan Indy S1 total** from `Bouillon 2026 & 2027 Volume - 4.28.2026.xlsx` (six S1 SKUs). This is a **stress-test nameplate**, not a validated physical maximum.
- **Without extra shift:** capacity at OEE `p%` = `11,163.9 × p/100`.
- **With extra shift:** `C100_shift = 11,163.9 × (160/120) = 14,885.2 t/yr` at 100% OEE; capacity at `p%` = `14,885.2 × p/100`.
- **Headroom** = capacity minus **7,475 t/yr** (H2 2025 annualized Indy reference) so results stay comparable to the `C100 = 7,475` table above.

### When to use which target pair

| Use **Table A** (`8,044` / `10,309`) | Use **Table B** (`T1` / `T2`) |
|---|---|
| **Scenario 1 / transfer narrative** aligned with `analysis/week2_scenario1.md`. | **Plan reconciliation** — “does the **2026 volume book** imply a line story that fits this nameplate?” |
| **8,044 t/yr** ≈ Lerma FY2025 S1 pool (steady-state “base S1” bar in that doc). | **T1 (11,163.9)** = **2026 plan Indy S1** in the workbook — same number as `C100`, so Table B **T1** is mainly a **consistency check** (you need ~100% OEE no-shift to clear it). |
| **10,309 t/yr** = H2 Indy run (`7,475`) + CHK 6 residual at Lerma (`2,834`) in that framing — **capacity vs the flagship lever**. | **T2 (15,266.9)** = `11,163.9 + 4,103.0` — **all 2026 S1 tonnes if Lerma were zero**; **stress case**, often above one line at `160/120` uplift. |
| Best for **executive slides** and **one line of sight** with Week-2 Scenario 1. | Best for **finance / supply** when the audience anchors on the **Excel** plan, or when you must **flag a structural gap** vs full consolidation. |

**Facts:** The two target pairs **measure different questions**. They are **not** interchangeable — show **Table A** for Scenario 1, **Table B** for workbook truth tests (or show **both** with the table above as the legend).

---

### Table A — Scenario 1 gates (`8,044` / `10,309` t/yr)

**Targets:** same definitions as the `C100 = 7,475` section — **8,044** (base S1), **10,309** (full S1 in `week2_scenario1.md` framing).

| OEE | No shift capacity (t/yr) | No shift headroom (t/yr) | No shift: 8,044 / 10,309 | Extra shift capacity (t/yr) | Extra shift headroom (t/yr) | Extra shift: 8,044 / 10,309 |
|---:|---:|---:|---|---:|---:|---|
| 40% | 4,466 | -3,009 | No / No | 5,954 | -1,521 | No / No |
| 45% | 5,024 | -2,451 | No / No | 6,698 | -777 | No / No |
| 50% | 5,582 | -1,893 | No / No | 7,443 | -32 | No / No |
| 55% | 6,140 | -1,335 | No / No | 8,187 | 712 | Yes / No |
| 60% | 6,698 | -777 | No / No | 8,931 | 1,456 | Yes / No |
| 65% | 7,257 | -218 | No / No | 9,675 | 2,200 | Yes / No |
| 70% | 7,815 | 340 | No / No | 10,420 | 2,945 | Yes / Yes |
| 75% | 8,373 | 898 | Yes / No | 11,164 | 3,689 | Yes / Yes |
| 80% | 8,931 | 1,456 | Yes / No | 11,908 | 4,433 | Yes / Yes |
| 85% | 9,489 | 2,014 | Yes / No | 12,652 | 5,177 | Yes / Yes |
| 90% | 10,048 | 2,573 | Yes / No | 13,397 | 5,922 | Yes / Yes |
| 95% | 10,606 | 3,131 | Yes / Yes | 14,141 | 6,666 | Yes / Yes |
| 100% | 11,164 | 3,689 | Yes / Yes | 14,885 | 7,410 | Yes / Yes |

**Break-even OEE (Table A, `C100` = 11,163.9):**

- No extra shift: **~72.1%** for **8,044**; **~92.3%** for **10,309**.
- With extra shift: **~54.0%** for **8,044**; **~69.3%** for **10,309**.

---

### Table B — 2026 workbook gates (`T1` / `T2`)

**Targets (six S1 SKUs, 2026 plan, same workbook as `C100`):**

- **T1:** **11,163.9 t/yr** — 2026 plan Indy S1 (equals `C100`).
- **T2:** **15,266.9 t/yr** = `11,163.9 + 4,103.0` — 2026 plan S1 if **all** those tonnes ran at Indy (Lerma S1 remaining from the book added to Indy).

| OEE | No shift capacity (t/yr) | No shift headroom (t/yr) | No shift: T1 / T2 | Extra shift capacity (t/yr) | Extra shift headroom (t/yr) | Extra shift: T1 / T2 |
|---:|---:|---:|---|---:|---:|---|
| 40% | 4,466 | -3,009 | No / No | 5,954 | -1,521 | No / No |
| 45% | 5,024 | -2,451 | No / No | 6,698 | -777 | No / No |
| 50% | 5,582 | -1,893 | No / No | 7,443 | -32 | No / No |
| 55% | 6,140 | -1,335 | No / No | 8,187 | 712 | No / No |
| 60% | 6,698 | -777 | No / No | 8,931 | 1,456 | No / No |
| 65% | 7,257 | -218 | No / No | 9,675 | 2,200 | No / No |
| 70% | 7,815 | 340 | No / No | 10,420 | 2,945 | No / No |
| 75% | 8,373 | 898 | No / No | 11,164 | 3,689 | Yes / No |
| 80% | 8,931 | 1,456 | No / No | 11,908 | 4,433 | Yes / No |
| 85% | 9,489 | 2,014 | No / No | 12,652 | 5,177 | Yes / No |
| 90% | 10,048 | 2,573 | No / No | 13,397 | 5,922 | Yes / No |
| 95% | 10,606 | 3,131 | No / No | 14,141 | 6,666 | Yes / No |
| 100% | 11,164 | 3,689 | Yes / No | 14,885 | 7,410 | Yes / No |

**Break-even OEE (Table B, `C100` = 11,163.9):**

- **No extra shift:** **~100.0%** OEE for **T1**; **~136.8%** for **T2** (infeasible on this nameplate without more hours or higher effective capacity).
- **With extra shift:** **~75.0%** OEE for **T1**; **~102.6%** for **T2** (T2 still above 100% at this `C100_shift`).

**Read (Table B):** **T1** lines up with the plan anchor — useful to show **plan vs nominal line ceiling**. **T2** is a **deliberate overload** test: if it fails, that is **expected** unless the business assumes **more weekly hours**, **debottlenecking**, or **split production** — not a sign the table is “wrong.”




## Shift patterns (context for capacity uplift)

### 1. Three-shift pattern vs four-shift pattern

| | **3-shift pattern** | **4-shift pattern** |
|---|---|---|
| **What it usually means** | Three production crews rotate to cover the **intended operating hours** (e.g. three bands per day on working days). | A **fourth crew** (or a **4-crew rotation**) so the line can run **more hours per week** and/or **cover weekends** without relying on the same three crews for continuous overtime. |
| **Typical calendar** | Often aligned with **5-day** production (see below); weekend often **no routine production** on the filling line. | Often used to move toward **6- or 7-day** coverage, or to **extend daily/weekly hours** while keeping legal rest and handovers manageable. |
| **Link to this file** | `Info/info.md` describes Line 15 in 2025 as **120 hrs/week** vs **160 hrs/week** on other lines — that gap is the kind of difference a **4th crew / longer weekly pattern** is meant to close (not necessarily a literal “4 shifts per day” everywhere; naming varies by site). | The **1.333×** uplift in the OEE tables (`160/120`) is a **hours-ratio placeholder** until operations confirms the exact roster. |

### 2. What a **5-day pattern** looks like

- **Calendar:** The site plans **routine production Monday–Friday**; **Saturday–Sunday** are typically **non-production** for the line (or only staff for utilities, sanitation window, or emergency cover — site-specific).
- **Within each weekday:** Shifts still **hand over** (e.g. days / afternoons / nights) so the line can run up to **24 hours per day on those five days** if the roster supports it — or fewer hours if the business chooses (e.g. **24/5** vs shorter days).
- **Why it matters:** Capacity models often show **“24/5”** as a step between **lighter 5-day** patterns and **7-day** patterns; your **120 vs 160 hrs/week** comparison is essentially **how many productive line-hours fit inside that 5-day (or broader) envelope**.

### 3. Benefits and constraints

**Benefits**

- **More productive hours** without new equipment → higher **effective t/yr** and **headroom** for S1 / insourcing.
- **Faster trajectory** to absorb transferred volume; may **defer** line duplication or heavy CapEx if debottlenecking + labor covers the gap.
- **Smoother coverage** than permanent overtime on three crews (when a true fourth crew exists).

**Constraints**

- **Labor:** hiring, training, retention, wage structure, union agreements, **overtime** vs **straight-time** economics.
- **OEE does not scale 1:1:** more hours can mean **more changeovers**, **fatigue**, **handover loss**, and **lower night-shift performance** unless managed.
- **Non-line bottlenecks:** **warehouse**, **palletizing**, **QC**, **materials**, **sanitation** — extra shift on filler may expose the next constraint.
- **Fixed windows:** **planned maintenance**, **deep clean**, **seasonal shutdowns** — reduce realized hours vs nominal roster.
- **Planning discipline:** mix, SKU complexity, and **insourcing scenarios** (e.g. 40.5 oz) can **eat** nominal headroom even when hours rise.

---

