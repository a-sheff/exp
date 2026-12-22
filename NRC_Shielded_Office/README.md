# NRC / ASHRAE RP-838 & NIST Shielded vs. Exposed Office Sprinkler Suppression Benchmarks (`NRC_Shielded_Office`)

## 1. Primary Peer-Reviewed & Archival Open-Access Sources (Class `(a)`)

1. **Lougheed, G. D. (1997).** *"Expected Size of Shielded Fires in Sprinklered Office Buildings."* **NRCC-40106**, National Research Council Canada (Institute for Research in Construction), published in *ASHRAE Transactions: Symposia*, Vol. 103, Part 1, pp. 395--410 (summarizing ASHRAE RP-838 Phase 1 & Phase 2 medium- and full-scale sprinklered office calorimeter programs, Lougheed & Carpenter 1996).
   - **Open-Access Primary PDF on Disk:** `exp/raw_sources/trackC_NRC_Lougheed_Shielded_Workstation.pdf` (`767,653 bytes`, SHA-256 `43d684f917b1235a1fe2576dfc595e201df63ff3dc2c76dfa18bc702ced77c96`).
   - **Official Repository URL:** `https://nrc-publications.canada.ca/eng/view/accepted/?id=8a3a0def-4870-482c-a0be-482faf5e8648`
2. **Evans, D. D. (1993).** *"Sprinkler Fire Suppression Algorithm for HAZARD."* **NISTIR 5254**, Building and Fire Research Laboratory, National Institute of Standards and Technology, Gaithersburg, MD, August 1993.
   - **Open-Access Primary PDF on Disk:** `exp/raw_sources/trackC_Madrzykowski_Vettori_NISTIR_5254.pdf` (`992,851 bytes`, SHA-256 `a918ffffff6bc84e131cbe45eff70b124e775c2be9cfc916a057f47035299813`).
   - **Official Repository URL:** `https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir5254.pdf`
3. **Madrzykowski, D., & Vettori, R. L. (1992).** *"A Sprinkler Fire Suppression Algorithm for the GSA Engineering Fire Assessment System."* **NISTIR 4833**, Building and Fire Research Laboratory, National Institute of Standards and Technology, Gaithersburg, MD, October 1992.
   - **Open-Access Primary PDF on Disk:** `exp/raw_sources/NISTIR_4833.pdf` (`2,954,739 bytes`, SHA-256 `71cb932a2683696a33c95a73ba6b0da2b09f5321a4f75b146b7f7d9fbf265959`).
   - **Official Repository URL:** `https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir4833.pdf`

---

## 2. Experimental Facility, Shielding Geometry, Sprinklers & Instrumentation

### 2.1 NRCC Full-Scale Sprinklered Office Facility (Lougheed 1997, pp. 397--400)
- **Compartment Geometry:** `94 m^2` (`1012 ft^2`) floor area, `2.74 m` (`9.0 ft`) ceiling height (`Figure 1`, p. 398), vented to an oxygen-depletion calorimeter exhaust hood (`~3.0 m^3/s` nominal fan flow in Tests 23--30; natural vent with fan off in Test 31; `~40 s` exhaust transit lag from the test bay to the oxygen analyzer).
- **Sprinkler Grid & Hydraulics:** Four standard-response `13 mm` (`1/2 in`) pendent sprinklers (`74.0 C` / `165 F` activation rating, `K = 80.0 L/(min*bar^0.5)`) arranged on a `4.6 m x 4.6 m` (`15 ft x 15 ft`) square grid (`20.9 m^2` / `225 ft^2` coverage per sprinkler).
  - **Light-Hazard Design Density (Tests 23, 26, 28, 29, 30, 31):** `4.1 mm/min` (`0.10 gpm/ft^2`), corresponding to **`86.0 L/min`** (`22.5 gpm`, `P = 1.16 bar`) per operating head.
  - **Elevated Density Sensitivity (Test 25):** `8.2 mm/min` (`0.20 gpm/ft^2`), **`172.0 L/min`** (`45 gpm`) per head.
- **Open-Plan `3.0 m x 3.0 m` (`10 ft x 10 ft`) Shielded Office Module (`Figure 2`, p. 399):**
  - Surrounded on four sides (with doorway opening) by `1.22 m` (`4.0 ft`) high fire-retardant fabric/fiberglass acoustical office partitions.
  - **Horizontal Spray Shielding (`~2.7 m^2` total overhanging desk/table area at `Z ~ 0.75 m`):** Two wood-top office desks (`57--82 kg` combustible wood/drawers each) and one wood-top reference table (`37 kg`), each creating `~0.9 m^2` (`10 ft^2`) horizontal overhang that blocks direct downward sprinkler spray (`ALLOW_UNDERSIDE_PARTICLES=.FALSE.` on `IOR=-3` underside faces unless upward splash impacts).
  - **Under-Desk Shielded Cellulosic Load:** Corrugated cardboard file boxes (`365 mm x 500 mm x 305 mm`, `9.5 kg` paper/box) stacked beneath the desks and table. In medium-scale calibration tests (pp. 399--400), `4, 8, 12` under-table boxes produced `150, 275, 400 kW` unsprinklered peaks and sustained `50--100 kW` shielded burning plateaus for `15--20 min` under `4.1 mm/min` spray.
  - **Exposed & Semi-Shielded Polymeric/Cellulosic Load:** `2--3` upholstered office chairs (`9.5 kg` combustible foam/fabric/shell each), desktop paper files, and personal computer monitor/casing (`Test 30` included a plastic-cased PC, producing `Q_act = 460 kW` at `122 s` and `Q_peak = 800 kW`).
  - **Ignition Protocol:** `25 kW` propane T-burner ignited at `t = 120 s` (`2.0 min`) and shut off at `t = 300 s` (`5.0 min`, `180 s` burner exposure), positioned either outside the corner (`Ignition A`) or inside between the table and workstation (`Ignition B`).
- **Instrumentation & Experimental Uncertainties:**
  - **Oxygen-Depletion HRR (`Figure 3`, p. 402):** Exhaust-duct oxygen consumption calorimetry (`+/-8--10%` expanded HRR uncertainty; `~40 s` transport delay to analyzer).
  - **Ceiling Thermocouple Trees (`Figure 4`, p. 404):** Thermocouples at `25, 150, 300 mm` below the ceiling across 8 trees (`+/-2 C` radiative/bead uncertainty during water spray). In `Test 30`, ceiling temperature peaked at `325 C` (`<= 60 s` above `200 C`) and remained `< 100--110 C` throughout the `25 min` shielded burn.
  - **Cold-Smoke Carbon Monoxide (`Figures 5, 6, 7`, pp. 405--406):** Non-dispersive infrared (NDIR) dry-basis `CO` sampling `150 mm` below the ceiling at the northwest corner (`Figure 5`), room center (`Figure 6`), and in the `3.0 m^3/s` exhaust duct (`Figure 7`, `+/-0.01 vol%` uncertainty). Because spray cooling quenches gas-phase `CO -> CO2` oxidation (`T_gas < 800--900 K`) while deep-seated under-desk pyrolysis continues, ceiling `CO` persisted at **`0.16--0.50 vol%` (`1600--5000 ppm`)** (`0.16--0.28%` in `Test 30`, `0.50%` in `Test 31`) and exhaust-duct `CO` persisted at **`0.05--0.15 vol%`** (`0.1--0.5 g/s` steady `CO` generation; `0.20--0.25 vol%` in `Test 31`).

### 2.2 Shielded vs. Exposed Exponential Suppression Decay Spectrum (Evans 1993 `NISTIR 5254 Table 1`, p. 7; Madrzykowski & Vettori 1992 `NISTIR 4833`)
- Direct calorimeter comparison under `~4.2 mm/min` (`0.10 gpm/ft^2`) pendent sprinkler spray demonstrating a **78-fold increase in post-activation exponential decay time constant `tau`** (`Q(t) = Q_act * exp(-(t - t_act)/tau)`) from open exposed fuel to deep-seated under-desk shielding:
  - **Unshielded Exposed Vinyl/PU-Foam Sofa:** `Q_act = 280 kW`, **`tau = 9.1 s`** (`k = 0.1099 s^-1`) -- rapid direct wetting and extinguishment.
  - **Lightly Shielded Workstation II / Open Papercart:** `Q_act = 700--710 kW`, **`tau = 21.3--21.7 s`** (`k = 0.0461--0.0469 s^-1`).
  - **Moderately Shielded Executive Office / Office II:** `Q_act = 425--545 kW`, **`tau = 30.4--41.3 s`** (`k = 0.0242--0.0329 s^-1`).
  - **Heavily Shielded Office I (Under-Desk Paper Boxes):** `Q_act = 950--1085 kW`, **`tau = 230.0 s`** (`k = 0.00435 s^-1`).
  - **Deeply Shielded Workstation I & NRCC RP-838 Open-Plan Office (`Test 30`):** `Q_act = 460--1365 kW`, **`tau = 645.2--713.0 s`** (`k = 0.00140--0.00155 s^-1`).

---

## 3. CSV Files in `exp/NRC_Shielded_Office/`

| CSV File | Rows | Description & Primary PDF Provenance |
| :--- | :---: | :--- |
| `NRC_NIST_Shielded_vs_Exposed_Summary.csv` | 14 | Full-scale test matrix combining all 7 NRCC RP-838 open-plan office tests (`Tests 23, 25, 26, 28, 29, 30, 31` from Lougheed 1997 `Table 1`, p. 400) and all 7 NIST furnishing shielding classes (`Sofa` through `Workstation I` from Evans 1993 `NISTIR 5254 Table 1`, p. 7 / `NISTIR 4833`). |
| `NRC_OpenPlan_Test30_Test29_HRR_Temp_CO.csv` | 31 | `0--30 min` (`0--1800 s`, burner ignition at `120 s`) 400-dpi tick-calibrated digitization of Lougheed (1997) `Figure 3` (`Design fire` envelope, `Test 30` heavy shielded load, `Test 29` single-head NW corner load), `Figure 4` (`Test 30` Tree G peak ceiling temperature), `Figures 5 & 6` (NW & room-center ceiling dry `CO vol%`), and `Figure 7` (`3 m^3/s` exhaust-duct dry `CO vol%`). |

---

## 4. Corresponding FDS 6.11.2 Validation Suite

- **Directory:** `fds/Validation/NRC_Shielded_Office/`
- **Input Decks (paired zero-`E_COEFFICIENT` physics contrast):**
  1. `FDS_Input_Files/NRC_Shielded_Office_Test_30.fds` (`CHID='NRC_Shielded_Office_Test_30'`): Full-scale `3.0 m x 3.0 m` partitioned open-plan office module beneath `74.0 C` standard-response pendent sprinklers (`K = 80.0`, `86 L/min/head`), with `Z = 0.80 m` overhanging wood desks/table shielding under-desk cellulosic paper boxes (`ALLOW_UNDERSIDE_PARTICLES=.FALSE.`) and 2-step `CO -> CO2` spray-quench chemistry (`WATER_SUPPRESSION=.TRUE.`, `SPRAY_CO_QUENCH_ENHANCEMENT=.TRUE.`, `COUNTERCURRENT_QUENCH_SLOWDOWN=.TRUE.`).
  2. `FDS_Input_Files/NRC_Exposed_Sofa_NISTIR_4833.fds` (`CHID='NRC_Exposed_Sofa_NISTIR_4833'`): Unshielded exposed polyurethane-foam sofa under `68.0 C` pendent sprinkler (`94.6 L/min`, `4.2 mm/min`) using **identical** `&MISC` and 2-step `&REAC` physics (zero `E_COEFFICIENT`), demonstrating rapid unshielded quench (`tau ~ 9--15 s`) versus `NRC_Shielded_Office_Test_30`'s persistent under-desk burning plateau and elevated post-sprinkler cold-smoke `CO`.
