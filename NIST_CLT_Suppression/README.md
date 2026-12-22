# NIST / FPL / NRC Cross-Laminated Timber (CLT) Compartment Suppression & Post-Shutoff Re-Ignition Benchmarks

Peer-reviewed open-access experimental benchmarks quantifying automatic residential sprinkler control, delayed manual sprinkler/deluge knockdown of post-flashover exposed Cross-Laminated Timber (CLT) compartments, and autonomous post-shutoff re-ignition when water application is terminated prematurely.

## Primary On-Disk PDF Provenance (`exp/raw_sources/`)

Every row in `NIST_RISE_CLT_Suppression_Summary.csv` and `NIST_CLT_Delayed_vs_ShortPulse_TimeSeries.csv` is transcribed from printed tables or pixel-digitized at 400 dpi from the following on-disk primary reports:

1. **Zelinka, S.L., Hasburgh, L.E., Bourne, K.J., Tucholski, D.R., & Ouellette, J.P. (2018)**. *Compartment Fire Testing of a Two-Story Mass Timber Building*. General Technical Report **FPL-GTR-247**, USDA Forest Products Laboratory, Madison, WI, 475 pp.
   - **On-Disk Primary PDF**: `exp/raw_sources/step4_FPL_GTR_247_Zelinka_2018_CLT.pdf`
   - **Verified Tables & Figures**:
     - **Table 2 (p. 17; PDF p. 19)**: Sprinkler schedule in the two-story CLT apartment (`570 MJ/m^2` furniture fuel load): four Globe `GL3010` pendent residential heads (`K = 43.2 L/(min*bar^0.5)` = `3.0 gpm/psi^0.5`, `68.4 C` / `155 F` rating) and five Tyco `TY1334` rapid-response sidewall heads (`K = 60.6 L/(min*bar^0.5)` = `4.2 gpm/psi^0.5`, `68.4 C` / `155 F` rating), NFPA 13R design density `2.04 mm/min` (`0.05 gpm/ft^2`).
     - **Table 13 (p. 49; PDF p. 51) & Table 14 (p. 50; PDF p. 52)**:
       - `Test 1` (100% gypsum-encapsulated, unsprinklered): Living room flashover `13:27` (`807 s`), bedroom flashover `17:20` (`1040 s`), peak HRR `18.5 MW` at `18:56` (`1136 s`), total heat released `34,030 MJ`.
       - `Test 2` (partially exposed CLT walls, unsprinklered): Living room flashover `11:42` (`702 s`), peak HRR `23.3 MW` at `19:04` (`1144 s`), total heat released `39,900 MJ`.
       - `Test 3` (partially exposed CLT walls, unsprinklered): Living room flashover `12:37` (`757 s`), peak HRR `20.9 MW` at `20:37` (`1237 s`), total heat released `29,150 MJ`.
       - `Test 4` (100% exposed CLT ceiling and walls in bedroom/living room, automatic sprinklers): Automatic activation at `2:37` (`157 s`), no flashover, peak HRR and total energy released reported verbatim in Table 14 as `Negligible`.
       - `Test 5` (100% exposed CLT ceiling and walls in bedroom/living room, manual delayed activation; Appendix 5 Test ID `223940`, Table 1 p. 408 / PDF p. 410 & p. 415 / PDF p. 417): Bedroom window broken at `16:31` (`991 s`), sprinklers manually activated at `23:00` (`1380 s`, ceiling sprinkler thermocouple peak `906.3 C`), peak HRR `5.7 MW` at `23:13` (`1393 s`), total heat released `2,950 MJ`, rapid sustained knockdown with zero post-suppression regrowth.
     - **Figure 100 (p. 50; PDF p. 52)**: Full-test Fire Products Collector HRR curve (`Test 5` green trace pixel-digitized at 400 dpi from `0.0` to `29.0 min` in `NIST_CLT_Delayed_vs_ShortPulse_TimeSeries.csv`).

2. **Ko, Y.J., & Elsagan, N. (2023 [online 2022])**. "Investigation of the performance of fire suppression systems in the protection of mass timber in residential occupancy." *Indoor and Built Environment* 32(1), 231–242 (National Research Council Canada, Ottawa; DOI: `10.1177/1420326X221089821`).
   - **On-Disk Primary PDF**: `exp/raw_sources/step4_Ko_Elsagan_2022_NRC_MassTimber_Suppression.pdf`
   - **Verified Tables & Figures**:
     - **Table 1 & Table 2 (p. 234; PDF p. 6)**: Exposed Spruce-Pine-Fir (SPF) CLT room (`2.4 m` ceiling height, wood crib + simulated polyurethane foam furniture corner fire package) comparing High-Pressure Water Mist (`Type A`, `K = 2.4 L/(min*bar^0.5)`, `51.7 bar`, `0.9 mm/min` in `Test 1`; `Type B`, `K = 4.1 L/(min*bar^0.5)`, `80.3 bar`, `2.0 mm/min` in `Test 3`), Low-Pressure Water Mist (`Type C`, `K = 16.5 L/(min*bar^0.5)`, `8.6 bar`, `48.4 L/min`, `2.7 mm/min` in `Test 6`), and Residential Sprinklers (`Type D`, `K = 43.2 L/(min*bar^0.5)`, `0.94 bar`, `2.3 mm/min` in `Test 10`, `79 C` thermal element).
     - **Section "Results" & Figure 4 (p. 235; PDF p. 7)**: Crib flame temperature at `0.4 m` height above the wood crib (Thermocouple Tree 1), pixel-digitized at 400 dpi from `0.0` to `20.0 min` in `NIST_CLT_Delayed_vs_ShortPulse_TimeSeries.csv`:
       - **`Test 10` (Sustained Residential Sprinkler Type D)**: Nozzle #1 activated at `1.3 min` (`78 s`) and Nozzle #2 activated at `2.3 min` (`138 s`), knocking crib flame temperature down from `725.5 C` to `40.9 C` by `4.0 min` and holding `< 31 C` permanently through `20.0 min`.
       - **`Test 6` (LPWM Type C Closed at `10.0 min` -> Autonomous Post-Shutoff Re-Ignition)**: Nozzle #1 activated at `1.57 min` (`94.2 s`), knocking crib flame temperature down from `757.3 C` (`4.0 min`) to `31.8-38.2 C` (`6.0-10.0 min`). When the suppression valve was closed at `10.0 min` (`600 s`), residual glowing wood/CLT re-ignited autonomously without external ignition, driving flame temperature back up to `497.3 C` at `12.0 min` (`479.1 C` at `12.3 min`).

3. **Su, J., Lafrance, P.-S., Hoehler, M., & Bundy, M. (2018)**. *Fire Safety Challenges of Tall Wood Buildings – Phase 2: Task 2 & 3 – Cross Laminated Timber Compartment Fire Tests*. FPRF-2018-01 / NIST (`exp/NIST_CLT_Compartments/NIST_CLT_Compartments_Summary.csv` & `exp/raw_sources/step4_NIST_TN_1996.pdf`):
   - Unsprinklered `9.1 m x 4.6 m x 2.7 m` 5-ply (`175 mm`) SPF CLT compartment baselines (`550 MJ/m^2` residential fuel load): `Test 1-4` (`100%` exposed CLT ceiling, `PHRR = 13,114 kW` at `721.8 s`, `THR = 35,941 MJ`) and `Test 1-6` (exposed CLT ceiling and wall, `PHRR = 12,910 kW` at `622.8 s`, `THR = 78,200 MJ`).

## Benchmark CSV Files

- **`NIST_RISE_CLT_Suppression_Summary.csv`**: 11 primary-PDF-verified compartment tests spanning `FPL-GTR-247` Tests 1–5, `Ko & Elsagan (2022)` Tests 1, 3, 6, 10, and `Su et al. (2018)` Tests 1-4 & 1-6, with `Primary_PDF` and `Source_Location` columns on every row.
- **`FPL_GTR247_Test5_Delayed_Sprinkler_HRR.csv`**: 22 400-dpi pixel-digitized time-series measurements (`0.0–29.0 min`, wide `fdsplotlib`-compatible format) from `FPL-GTR-247 Figure 100` (`Test 5` delayed-sprinkler HRR knockdown from `5.7 MW` at `1393 s` down to `0.34 MW`).
- **`NIST_CLT_Delayed_vs_ShortPulse_TimeSeries.csv`**: 25 400-dpi pixel-digitized wide `fdsplotlib`-compatible time-series rows (`0.0–20.0 min`) from `Ko & Elsagan (2022) Figure 4` comparing `Test10_Sprinkler_TypeD_FlameTemp_C` (permanent quench `< 31 C`) against `Test6_LPWM_10minShutoff_FlameTemp_C` (`10.0 min` valve-shutoff autonomous re-ignition to `497.3 C`).
