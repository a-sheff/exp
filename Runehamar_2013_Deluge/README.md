# Runehamar Tunnel 2013 Large-Droplet FFFS Deluge Series & FHWA-HIF-24-005 / Issue #11495 Backlayering

- **Primary Sources**:
  1. H. Ingason, G. Appel & Y.Z. Li, *Large scale fire tests with fixed fire fighting system in Runehamar tunnel*, SP Report 2014:32, SP Technical Research Institute of Sweden / Trafikverket, 2014 (`exp/raw_sources/Runehamar_2013_SP_2014_32.pdf`, 43 pp., DiVA `diva2:1738190`).
  2. GitHub `firemodels/fds` Issue #11495 (*Backlayering and changes with grid resolution*, `exp/raw_sources/FDS_Issue_11495.json` & `FDS_Issue_11495_comments.json`) + FHWA-HIF-24-005 findings (note: `fhwa.dot.gov` timed out & `rosap.ntl.bts.gov` returned HTTP 403; exact Issue #11495 grid-study data procured directly from GitHub API).
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Geometry, Boundary Conditions & Benchmarks
- **Runehamar Tunnel (Tests 1–6)**: 1.6 km rock tunnel, ~9 m wide x ~5.6 m high cross-section (`4.65 m` nozzle height, `3.85 m` steel cover top), longitudinal airflow `3.0 m/s` (nominal `2–3 m/s`).
- **Fuel Load**: 420 EUR wood pallets (`0.8 x 1.2 x 0.143 m`, ~24 kg each, 15–20% moisture, 10 pairs of 2x21 stacks on `0.2 m` concrete slabs -> `8.4 m` long x `2.4 m` wide x `3.03 m` high, ~10 t, ~180 GJ) + 21-pallet target 5 m downstream (+9 GJ = 189 GJ total). Covered with top/front/back steel plates (removed in Test 5; tarpaulin added in Test 4). Ignited by two `0.2 x 0.8 m` heptane pans (2.5 L each, ~500 kW total).
- **Deluge System**: 6 Tyco TN-25 (T-Rex) horizontal sidewall large-droplet nozzles (`K = 360 lpm/bar^0.5` at `1.1 bar` -> `375 L/min` each, `5 m` spacing over `30 m` zone -> `2,250 L/min`, `10 mm/min` design density), triggered manually `2–12 min` after first ceiling TC reached `141 C`.
- **Key Experimental Results (`Tables 1–3` & exact vector-extracted `Appendix A` HRR curves)**:
  - Suppressed Tests 1–5: `Q_max` held to `11.0–39.6 MW` (`17.7, 18.5, 15.2, 11.0, 39.6 MW`), target flux `0.5–2.0 kW/m^2` (no target ignition), max ceiling temp `400–800 C`.
  - Free-burn Test 6 (coupling bolt failed): `Q_max = 78.9 MW`, `E_tot = 189.7 GJ` (all 441 pallets consumed), peak ceiling temp `1,366 C` at `x = 4.5 m`, target flux `39 kW/m^2` (target ignited at 28 min).
- **Backlayering Grid-Refinement Benchmark (`Issue #11495` / `FHWA-HIF-24-005`)**:
  - For a 50 MW tunnel fire, FDS default LES backlayering length diverged monotonically under mesh refinement: `12 m` (`dx=0.4 m`) -> `34 m` (`dx=0.2 m`) -> `55 m` (`dx=0.1 m`), with peak ceiling-jet velocity overpredicted by `60–70%`. Comment #26 reference case: `10 m` wide x `5 m` high tunnel, `50 MW` fire (`4.2 m` wide x `1.2 m` high, `chi_r=0.30`), `U_0 = 2.25 m/s` vs NFPA 502 `V_c = 2.1–2.3 m/s`.
