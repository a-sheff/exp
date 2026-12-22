# FM Global Group A Plastics (`CUP` vs. `CEP`) Calorimeter Suppression & Rack Water-Flux Benchmarks

Peer-reviewed open-access FM Global 20-MW Fire Products Collector / Water Application Apparatus (WAA) and Rack Delivered Density (RDD) calorimeter benchmarks quantifying Critical Delivered Flux (`CDF`), heat release rate at beginning of extinguishment (`Q_be`), Sprinkler Discharge Flux (`SDF`), and marginal-flux carton breach / fire regrowth vs. high-flux suppression across **Cartoned Unexpanded Plastic (`SPC` / Group A `CUP`)**, **Cartoned Expanded Plastic (`Cartoned Meat Trays` / Group A `CEP`)**, exposed plastics (`UUP`, `UEP`), and cellulosic Class 2–4 commodities.

## Primary On-Disk PDF Provenance (`exp/raw_sources/`)

Every row in `FM_GroupA_CUP_vs_CEP_Calorimeter_Summary.csv` and `FM_GroupA_Early_vs_Delayed_HRR_TimeSeries.csv` is transcribed verbatim from printed tables or pixel-digitized at 400 dpi from the following on-disk IAFSS / FM Global primary papers:

1. **Xin, Y., & Tamanini, F. (2008)**. "Assessment of Commodity Classification for Sprinkler Protection Using Representative Fuels." *Fire Safety Science* 9, 527–538 (DOI: `10.3801/IAFSS.FSS.9-527`, FM Global Research Campus, Norwood, MA; 56 suppression tests under the 20-MW Fire Products Collector).
   - **On-Disk Primary PDF**: `exp/raw_sources/step4_Xin_Tamanini_2008_IAFSS9_Commodities.pdf`
   - **Verified Tables & Figures**:
     - **Table 1 (p. 535; PDF p. 9)**: Direct comparison of WAA-derived Sprinkler Discharge Flux (`SDF`, `mm/min` for `4.6 m` fuel array in `7.6 m` building) against full-scale ceiling sprinkler test ranges (`mm/min` for `6.1 m` array in `9.1 m` building):
       - `Class 2`: `SDF = 6.9 mm/min` (full-scale `0.00–15.1 mm/min`)
       - `Class 3`: `SDF = 19.9 mm/min` (full-scale `12.2–17.9 mm/min`)
       - `Class 4`: `SDF = 19.9 mm/min` (full-scale `17.9–32.6 mm/min`)
       - `SPC` (`Group A CUP`, polystyrene cups in single-wall corrugated boxes): `SDF = 25.6 mm/min` (full-scale `24.4–32.6 mm/min`)
       - `Cartoned Meat Trays` (`Group A CEP`, expanded polystyrene foam meat trays in single-wall corrugated boxes): `SDF = 26.9 mm/min` (full-scale `24.4–32.6 mm/min`)
     - **Figure 8 & Figure 9 (p. 534; PDF p. 8)**: 400-dpi bar-height digitization (cross-checked against Table 1 to `<= 0.2 mm/min`) of 3-tier `CDF` (`mm/min`), measured `Q_be` (`kW` at beginning of extinguishment), `SDF` (`mm/min`), and FM Global Data Sheet 8-1/8-9 recommendations (`mm/min`) across all 7 representative commodities. Notably, `Cartoned Meat Trays (CEP)` develops **`Q_be = 10,828 kW`** (`1.67x` higher than `SPC/CUP`'s `Q_be = 6,465 kW` under identical hypothetical sprinkler actuation, driving `SDF_CEP = 26.9 > SDF_CUP = 25.6 mm/min`), while uncartoned `Exposed Meat Trays (UEP)` requires `CDF = 17.10 mm/min` (`285.0 g/(m^2*s)`) and `SDF = 39.1 mm/min` (`FM DS = 49.0 mm/min`).
     - **Figure 7 Left Panel (p. 534; PDF p. 8)**: 400-dpi pixel-digitized 20-MW Calorimeter Total HRR histories (`20–850 s`) for `SPC (Group A CUP)` at four top-applied water fluxes:
       - `m''_w = 12.2 mm/min` (`203.3 g/(m^2*s)`): Marginal/under-critical flux allows progressive carton breach and lateral flame propagation across the 4-pallet array, surging from `~8.9 MW` (`125 s`) to **`13.9–14.5 MW` (`585–600 s`)** (out-of-control termination).
       - `m''_w = 15.5, 18.3, 26.5 mm/min` (`258.3, 305.0, 441.7 g/(m^2*s)`): Controlled/suppressed trajectories knocking total HRR down to `1.44 MW`, `0.60 MW`, and `0.11–0.15 MW`, respectively.

2. **Yu, H.-Z., Lee, J.L., & Kung, H.-C. (1994)**. "Suppression of Rack-Storage Fires by Water." *Fire Safety Science* 4, 901–912 (DOI: `10.3801/IAFSS.FSS.4-901`, Factory Mutual Research Corporation).
   - **On-Disk Primary PDF**: `exp/raw_sources/step4_Yu_Lee_Kung_1994_IAFSS4_Rack_Suppression.pdf`
   - **Verified Table 1 (p. 904; PDF p. 4)**: Verbatim transcription of all 24 FMRC Standard `Plastic` (`Group A CUP`) multi-tier (`2x2x2`, `2x2x3`, `2x2x4`, `2x2x5`) calorimeter tests reporting HRR at water application `Q_0 (kW)`, delivered water flux per unit exposed surface area `m''_w (g/(m^2*s))`, exponential HRR decay/growth constant `k (s^-1)`, and `240 s` post-application energy ratio `Delta Q_a / Delta Q_a0`:
     - **High Exposed-Surface Water Flux (`>= 26–40.5 g/(m^2*s)`, e.g., Tests `28, 38, 39, 99, 101, 116, 137`)**: Preserves carton confinement and rapidly suppresses HRR (`k = +0.0076` to `+0.0152 s^-1`, `Delta Q_a / Delta Q_a0 = 0.124–0.339`).
     - **Marginal Exposed-Surface Flue Water Flux (`12.9–20.4 g/(m^2*s)`, e.g., Tests `46, 93, 108, 109, 117, 129`)**: Fails to arrest vertical-flue carton breach, yielding negative suppression rates (`k = -0.0015` to `-0.0087 s^-1`) and severe post-breach plastic HRR growth (`Delta Q_a / Delta Q_a0 = 1.078–2.663`).

3. **Supporting On-Disk FM Global / UMD References**: `Xin & Meredith (2014)` (*Fire Safety Science* 11:1198–1211, `exp/raw_sources/step4_Xin_Meredith_2014_IAFSS11_Idealized_Commodity.pdf`) and `exp/raw_sources/step4_UMD_Commodity_Classification_Framework.pdf`.

## Benchmark CSV Files

- **`FM_GroupA_CUP_vs_CEP_Calorimeter_Summary.csv`**: 31 primary-PDF-verified calorimeter rows (`7` representative commodities from `Xin & Tamanini 2008 Table 1 & Figs. 8–9` + `24` FMRC Standard `Plastic/CUP` multi-tier tests from `Yu, Lee & Kung 1994 Table 1`), with `Primary_PDF` and `Source_Location` on every row.
- **`FM_GroupA_Early_vs_Delayed_HRR_TimeSeries.csv`**: 16 400-dpi pixel-digitized 20-MW Calorimeter Total HRR time-series rows (`t = 20–850 s`) across `m''_w = 12.2, 15.5, 18.3, 26.5 mm/min` from `Xin & Tamanini (2008) Figure 7`.
