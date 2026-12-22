# RISE Battery Electric Vehicle (BEV) & ICEV Water-Spray Deluge Suppression Benchmarks

Peer-reviewed open-access full-scale experimental benchmarks from RISE Research Institutes of Sweden quantifying fixed open-nozzle water-spray deluge fire suppression, convective/total heat release rate control, and adjacent steel target screen cooling across matched Battery Electric Vehicles (BEVs) and Internal Combustion Engine Vehicles (ICEVs).

## Primary On-Disk PDF Provenance (`exp/raw_sources/`)

Every row in `RISE_EV_Battery_Deluge_Summary.csv` and `RISE_EV_Deluge_HRR_and_Cooling_TimeSeries.csv` is transcribed verbatim from printed tables or pixel-digitized at 400 dpi from the following on-disk primary publications:

1. **Arvidson, M., & Westlund, Ö. (2023)**. "Water Spray Fire Suppression Tests Comparing Gasoline-Fuelled and Battery Electric Vehicles." *Fire Technology* 59, 3391–3418 (DOI: `10.1007/s10694-023-01473-w`, open access CC-BY 4.0).
   - **On-Disk Primary PDF**: `exp/raw_sources/step4_Arvidson_Westlund_2023_FireTech_BEV_ICEV.pdf`
   - **Deluge Hydraulic Configuration (Section 5, pp. 3400–3401; PDF pp. 10–11)**:
     - Four open (non-automatic) pendent directional water-spray nozzles (`K = 80.6 (L/min)/bar^0.5`, `180 deg` uniformly filled medium-velocity spray cone, no strainer) installed on a `3.05 m x 3.05 m` grid (`9.3 m^2` per nozzle) at `5.0 m` clear height above the vehicle steel catch trays (`2.5 m x 6.0 m = 15 m^2`).
     - Nominal nozzle operating pressure `1.3 bar`, delivering `372 L/min` nominal total water flow (`10.0 mm/min` area discharge density) for a `30 min` (`1800 s`) discharge period following thermal-runaway / liquid-fuel involvement.
   - **Verified Tables & Figures**:
     - **Table 1 (p. 3392; PDF p. 2), Table 2 (p. 3400; PDF p. 10), & Table 3 (p. 3400; PDF p. 10)**:
       - **`ICEV1` (2022 Compact SUV, `1614 kg`, `52.2 L` gasoline)**: Water discharged `72–1872 s` (`372 +- 2.8 L/min`), `PHRR_tot = 7978 kW`, `PHRR_conv = 3594 kW`, max 5-min avg convective HRR `1467 kW`, `THR_water = 2637 MJ`, `THR_total = 5241 MJ`, peak gas temp above vehicle `340 C`, adjacent steel target screen max surface temp `407 C` (right) / `339 C` (left), lateral peak heat flux `98 / 138 kW/m^2`.
       - **`BEV1` (2022 Compact SUV Crossover, `2120 kg`, `82 kWh` total / `69.3 kWh` at `90%` SoC Li-NMC pouch pack)**: Water discharged `760–2560 s` (`12:40–42:40`, `373 +- 2.7 L/min`), `PHRR_tot = 2944 kW`, `PHRR_conv = 1195 kW`, max 5-min avg convective HRR `633 kW`, `THR_water = 2189 MJ`, `THR_total = 4510 MJ`, peak gas temp above vehicle `56 C`, adjacent steel target screen max surface temp `149 C` (right) / `139 C` (left), lateral peak heat flux `7 / 6 kW/m^2`, front/rear plate thermometers `43 / 87 C`.
       - **`ICEV2` (2021 Subcompact SUV, `1295 kg`, `39.6 L` gasoline)**: Water discharged `58–1857 s` (`371 +- 2.8 L/min`), `PHRR_tot = 5324 kW`, `PHRR_conv = 2323 kW`, max 5-min avg convective HRR `1006 kW`, `THR_water = 1784 MJ`, `THR_total = 4765 MJ`, peak gas temp above vehicle `135 C`, adjacent steel target screen max surface temp `277 C` (right) / `251 C` (left), lateral peak heat flux `44 / 59 kW/m^2`.
       - **`BEV2` (2021 Subcompact Crossover SUV, `1598 kg`, `50 kWh` total / `40.5 kWh` at `90%` SoC Li-NMC prismatic pack)**: Water discharged `1005–2805 s` (`16:45–46:45`, `374 +- 2.7 L/min`), `PHRR_tot = 1975 kW`, `PHRR_conv = 1138 kW`, max 5-min avg convective HRR `639 kW`, `THR_water = 1370 MJ`, `THR_total = 4474 MJ`, peak gas temp above vehicle `166 C`, adjacent steel target screen max surface temp `165 C` (right) / `163 C` (left), lateral peak heat flux `5 / 6 kW/m^2`, front/rear plate thermometers `36 / 76 C`.
     - **Figure 11 & Figure 12 (p. 3401; PDF p. 11)**: Total HRR (`kW`), Convective HRR (`kW`), and Water Flow Rate (`L/min`) histories (`0–90 min` at `2 min` intervals across all four tests) pixel-digitized at 400 dpi in `RISE_EV_Deluge_HRR_and_Cooling_TimeSeries.csv`.

2. **Bisschop, R., Willstrand, O., & Rosengren, M. (2020)**, "Handling Lithium-Ion Batteries in Electric Vehicles: Preventing and Recovering from Hazardous Events," *Fire Technology* 56, 2671–2694 (DOI: `10.1007/s10694-020-01038-1`, saved at `exp/raw_sources/step4_Bisschop_2020_FireTech_Handling_LiIon_EV.pdf`), paired with **Sauer, N.G., DiDomizio, M.J., Kesler, R.M., et al. (UL FSRI)** (`exp/UL_FSRI_BEV_ICEV/UL_FSRI_BEV_ICEV_Summary.csv`):
   - Provides unsuppressed full-scale free-burn BEV baselines matched by battery capacity (`E-TM-F`, `82 kWh`, `PHRR = 11,110 kW`, `THR = 8,697 MJ`; `E-NL-F`, `40 kWh`, `PHRR = 12,160 kW`, `THR = 7,219 MJ`), establishing `73.5–83.8%` peak HRR reduction under `10.0 mm/min` overhead deluge discharge while holding adjacent lateral steel screens at `<= 165 C` (`5–7 kW/m^2` lateral heat flux).

## Benchmark CSV Files

- **`RISE_EV_Battery_Deluge_Summary.csv`**: Verbatim test summary matrix from `Arvidson & Westlund (2023) Tables 1–3` (`ICEV1`, `BEV1`, `ICEV2`, `BEV2`) plus matched unsuppressed UL FSRI `82 kWh` and `40 kWh` BEV free-burn baselines (`Primary_PDF` and `Source_Location` on every row).
- **`RISE_EV_Deluge_HRR_and_Cooling_TimeSeries.csv`**: 46 wide `fdsplotlib`-compatible rows (`0–90 min` at `2 min` intervals) containing 400-dpi pixel-digitized `Total_HRR_kW`, `Conv_HRR_kW`, and `Water_Flow_L_min` columns for all four tests (`ICEV1`, `BEV1`, `ICEV2`, `BEV2`) from `Arvidson & Westlund (2023) Figures 11 & 12`.
