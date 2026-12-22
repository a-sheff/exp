# NISTIR 4833 / JFPE 1992 Office Furnishings & NBSIR 88-3696 Wood Crib Suppression

- **Primary Sources**:
  1. D. Madrzykowski & R.L. Vettori, *A Sprinkler Fire Suppression Algorithm for the GSA Engineering Fire Assessment System*, NISTIR 4833 (May 1992) & *Journal of Fire Protection Engineering* 4(4), pp. 151–163, 1992 (`exp/raw_sources/NISTIR_4833.pdf`, `exp/raw_sources/JFPE_1992_4_3_NISTIR4833.pdf`).
  2. W.D. Walton, *Suppression of Wood Crib Fires with Sprinkler Sprays: Test Results*, NBSIR 88-3696, January 1988 (`exp/raw_sources/NBSIR_88-3696_Walton_WoodCribs.pdf`), plus `NBSIR_88-3752.pdf`.
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Geometry, Boundary Conditions & Benchmarks
- **Wood Cribs (`NBSIR 88-3696`, Table 1 p. 20)**: Fir sticks `38 x 38 x 610 mm`, 6 sticks/layer, overall footprint `0.61 x 0.61 m` on `102 mm` concrete blocks; Single Crib = 8 layers (`0.30 m` high, ~21–25 kg, free-burn steady HRR `0.20–0.27 MW`); Double Crib = 16 layers (`0.61 m` high, ~41–48 kg / 100 lb nominal, free-burn steady HRR `0.42–0.50 MW`). Ignited with 600 mL heptane pan (`0.46 x 0.61 m`, 120 s burn); water applied after 330 s pre-burn across spray densities `0.014–0.126 mm/s` (`0.021–0.186 gpm/ft^2`). At `0.126 mm/s`, HRR dropped 60% within 60 s. Curve fit of `0.066` & `0.081 mm/s` cribs: `Q(t)/Q_act = 0.73 * exp(-0.00225 * t)`.
- **Eight Office Fuel Packages (`NISTIR 4833`, Tables 1–6)**: Burned on `2.44 x 2.44 m` (`5.9 m^2`) load cell under NIST oxygen-consumption hood (11 s sampling), ignited by 50 kW sand burner (`250 x 185 x 70 mm`, 380 mm high) for 200 s. Pendent sprinkler deflector at `2.35 m` height, `1.6e-3 m^3/s` (25 gpm), average spray density `0.07 mm/s` (`0.1 gpm/ft^2`, range `0.035–0.13 mm/s`).
- **Bounding Exponential Decay (`Eq. 1/4/7`)**: `Q(t) = Q_act * exp(-0.0023 * t)` bounds unshielded/moderately shielded packages; heavily shielded Secretarial Desk (`Q_act = 550 kW`) & Office I (`Q_act = 950–1100 kW` overshoot) exceeded the bound temporarily due to under-desk paper boxes.
