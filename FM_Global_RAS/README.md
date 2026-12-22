# FM Global Radiation-Activated Sprinklers (RAS)

- **Primary Source**: Jaap de Vries, *Radiation-Activated Sprinklers*, FM Global Research Technical Report, Project ID 0003058376, February 2017 (`exp/raw_sources/FM_Global_RAS_report.pdf`, 68 pp.).
- **URL**: https://www.fm.com/-/media/project/publicwebsites/fm/files/resources/research-technical-reports/radiationactivatedsprinklers-technicalresearchreport.pdf
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`), compatible with `firemodels/exp` & `FDS_validation_dataplot_inputs.csv`.

## Key Geometry, Boundary Conditions & Experimental Benchmarks
1. **Phase I — Radiant Panel Shadowing (`Figs. 2-4, 2-5, 2-6`, pp. 5–9)**:
   - Propane radiant panel (Detroit Radiant DR-160), flux calibration `q'' = 38.1 * exp(-x/75.0)` kW/m^2 (`x` in cm, 53–274 cm, 1.5–21 kW/m^2, R^2=0.98, Eq. 2-1 p.7).
   - Sprinkler A (74 C QR soldered, K=360 lpm/bar^0.5, RTI=24) tested at 0, 45, 90, 135, 180 deg vertical-axis rotations (frame-arm shadowing); Sprinkler B (68 C QR bulb, K=160, RTI=63) at 0 & 90 deg; Sprinkler C (141 C SR bulb, K=160, RTI=153) at 0 deg (requires >=16 kW/m^2 to activate within 600 s).
2. **Phase I — FPA Bare QR Soldered Link IR Temperature & 74 C Melt Plateau (`Figs. 2-10, 2-11, 2-14`, `Table 2-2`, pp. 10–17)**:
   - Calibrated link emissivity `0.867 +/- 0.013` (Table 2-2 uses `alpha = 0.876`), Ni alloy `L1 = 0.127 mm` (`rho=8280`, `cp=444`), Indalloy 158 solder `L2 = 0.0635 mm` (`rho=9580`, `cp_s=146`, `Delta_Hf = 39800 J/kg`, `m_s = 0.608 kg/m^2`, `T_m = 77.5 C` / link rating `74 C`), `h_c = 23–24.1 W/(m^2*K)`.
   - Exact vector-extracted IR temperature histories show transient heating, isothermal solder-melting plateau at ~73–75 C (Fig. 2-14: 12.0–17.5 s at 8 kW/m^2 before fusing at ~17.5 s), and bare link activation times from 245.9 s (2 kW/m^2) down to 13.0 s (10 kW/m^2).
3. **Phase II — RAS A & RAS B Prototypes (`Tables 3-1 to 3-6`, pp. 18–31)**:
   - Time-constant model (Eq. 3-16): `tau = 32.4 s` (RAS A), `47.0 s` (RAS B) at `h = 26.5 W/(m^2*K)`.
4. **Phase III — Open 1.0 m Diameter Heptane Pool Side-by-Side Tests (`Tables 4-1, 4-2`, pp. 32–39)**:
   - Circular pan `D = 1.0 m` (`A = 0.785 m^2`, 1.2 cm heptane layer, ~5 min burn, `m_dot = 44.6 g/s`, `Delta_Hc = 44.78 kJ/g`, `Q_dot = 2.0 MW`, `chi_r = 0.32`, `L_f = 4.1 m`).
   - Sprinklers mounted on 5.1 cm pipe at `z_l = 3.0 m` above pool, `x_l = 2.0 m` horizontal offset, no ceiling layer.
   - RAS A (Tests 2–6): 64–126 s (mean 94.8 s); RAS B dry-pipe (Tests 7–10): 81–139 s (mean 111.5 s); derived flux `2.8 +/- 0.39 kW/m^2` (40-node equal-weight model gives `2.7 kW/m^2`). Conventional QR glass-bulb sprinkler failed to activate in 9 of 10 runs (only activated in Test 3 when RAS A spray deflected flames onto it).
