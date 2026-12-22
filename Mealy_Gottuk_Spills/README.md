# Mealy, Benfer & Gottuk Thin-Film Unconfined Liquid Fuel Spill Fires (NIJ NCJ 238704)

- **Primary Source**: C.L. Mealy, M.E. Benfer & D.T. Gottuk (Hughes Associates), *Fire Dynamics and Forensic Analysis of Liquid Fuel Fires*, Final Report NIJ Grant 2008-DN-BX-K168, Document No. NCJ 238704, February 2011 (`exp/raw_sources/Mealy_Gottuk_NCJ_238704.pdf`, 237 pp., 63 tables).
- **URL**: https://www.ojp.gov/pdffiles1/nij/grants/238704.pdf
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Physics, Boundary Conditions & Benchmarks
- **Thin-Film Burning-Rate Reduction (`Tables 4.7–4.11`, `Eq. 7-4a/b` p. 169)**:
  - Depth coefficient `C_delta = 0.95 * (1 - exp(-0.71 * delta))` for gasoline and `C_delta = 0.91 * (1 - exp(-0.58 * delta))` for kerosene (`delta` in mm); recommended general thin-spill rule of thumb: `C_delta = 0.20` (~20% of deep-pool rate) for unconfined spills `<= 5 mm` vs `1.0` for `> 5 mm`.
  - Confirmed experimentally: `1 mm` gasoline on `0.372 m^2` concrete burned at `13 g/(s*m^2)` vs `33 g/(s*m^2)` at `20 mm` (39%), while unconfined `0.5–1.0 L` concrete spills (`delta = 0.47–0.80 mm`) burned at `5.8–19.7 g/(s*m^2)` (down to ~15–25% of Babrauskas deep-pool `55 g/(s*m^2)`).
- **Beer–Lambert Radiative Substrate Penetration (`Table D.1` p. D-2 / PDF p. 229 & Mealy et al. 2014)**:
  - Direct paired surface-vs-bottom Schmidt-Boelter gauges in `0.34 m` gasoline steel-pan fires measured `37/48 kW/m^2` (**77%**) & `39/41 kW/m^2` at `1 mm`, `34–38/65 kW/m^2` (**52–58%**) at `5 mm`, `7/50–53 kW/m^2` (**13–14%**) at `10 mm`, and `2/48–49 kW/m^2` (**4%**) at `20 mm` — directly validating the ~72% thin-film radiative substrate penetration benchmark!
- **Unconfined Spill Depths (`Table 7.1` p. 167, `Tables 4.15–4.16` pp. 73–74)**:
  - Overall mean equilibrium spill depth across all substrates: `0.72 +/- 0.34 mm` (Fuels only: `0.74 +/- 0.19 mm`; Coated Concrete `0.66 mm`, Smooth Concrete `0.53 mm`, Brushed Concrete `0.76 mm`, Vinyl `0.63 mm`, Plywood `1.02 mm`, OSB `1.04 mm`).
