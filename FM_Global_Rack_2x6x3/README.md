# FM Global 2x6x3 Corrugated Cardboard Rack Storage Suppression Series

- **Primary Sources**:
  1. Y. Wang, K.V. Meredith, X. Zhou, P. Chatterjee, Y. Xin, M. Chaos, N. Ren, S.B. Dorofeev, *Numerical Simulation of Sprinkler Suppression of Rack Storage Fires*, Fire Safety Science 11, pp. 1170–1183, 2014, DOI: `10.3801/IAFSS.FSS.11-1170` (`exp/raw_sources/FM_Global_Rack_fss_11-1170.pdf`).
  2. P. Chatterjee & K.V. Meredith, *Numerical Modeling of Sprinkler Activations and Spray Transport Under Sloped Ceilings*, FM Global Technical Report Project ID 0003055093 (`p15169`), November 2015 (`exp/raw_sources/FM_Global_p15169.pdf`).
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Geometry, Boundary Conditions & Benchmarks
- **Main Fuel Array**: 2x6x3 double-row rack (free burn: 2x4x3 under 20 MW calorimeter) of `1.07 m x 1.07 m x 1.07 m` pallet loads (3 nested double-wall corrugated cardboard boxes surrounding a metal liner on 4 corner metal point supports — eliminating wooden pallet uncertainty).
- **Clearances & Flues**: Bottom tier raised `0.13 m` above floor; vertical tier spacing `0.46 m` (`0.33 m` box-to-box gap shown in Fig. 1b; total rack height `4.24–4.57 m`); `0.15 m` longitudinal & transverse flue spaces; non-combustible 1x6x3 target array across a `1.22 m` aisle; `7.62 m` ceiling height (`3.05 m` ceiling clearance above top of array).
- **Ignition**: Center of bottom tier, 4 cellucotton igniters (`7.6 cm` dia x `7.6 cm` long), each soaked with 59 mL gasoline.
- **Sprinklers (`Table 2`, `3.05 m x 3.05 m` grid, center head above ignition)**:
  - **K14 pendent (QR)**: `K = 200 lpm/bar^0.5`, `RTI = 27.6 (m*s)^0.5`, `C = 0.692`, `T_act = 74 C`, `P = 3.45 bar`, `371 lpm`, `0.40 m` below ceiling. Triplicate activation: `47, 50, 40 s` (mean `45.7 s`); **1 head** immediately suppressed fire in all 3 tests.
  - **K11.2 upright (SR)**: `K = 160 lpm/bar^0.5`, `RTI = 90.0 (m*s)^0.5`, `C = 0.525`, `T_act = 141 C`, `P = 1.31 bar`, `183 lpm`, `0.20 m` below ceiling. Triplicate 1st activation: `62, 55, 76 s` (mean `64.3 s` at ~3 MW HRR); 2nd activation: `100, 97, 111 s` (mean `102.7 s`); total heads: `7, 5, 7` (mean `6.3`).
- **Actual Delivered Density (ADD)**: Single K11.2 at 1.31 bar vs 2.0 MW convective heptane plume: `5.85 L/(min*m^2)` inner columns, `6.41 L/(min*m^2)` intermediate columns (`2.6 L/(min*m^2)` simulated outer columns).
- **Free-Burn HRR (2x4x3)**: Exponential growth to ~10 MW at 85 s; linear spread 85–150 s to ~23 MW peak steady burning.
