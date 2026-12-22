# SH2IFT WP-3 Enclosed High-Pressure Gaseous Hydrogen Jet Fire Blowdown

- **Primary Source**: D. Muthusamy, *SH2IFT WP-3: Gaseous Hydrogen Jet Fires*, Gexcon Software / SINTEF SH2IFT Presentation (`exp/raw_sources/SH2IFT_H2_Jet_Gexcon.pdf`, 52 slides, slides 12 & 38–48).
- **URL**: https://www.sintef.no/contentassets/6ecf1efa828b4ecb987d54b6362007c3/sh2ift-gaseous-hydrogen-jet-fire-modelling-gexcon.pdf
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Geometry, Boundary Conditions & Benchmarks
- **Reservoir & Nozzle (`Slide 38`)**: `250 L` gaseous H2 reservoir at initial stagnation pressure `P_0 = 285 bar` (`2.85e7 Pa`), discharging through a `6.0 mm` (`0.006 m`) orifice over ~`120 s` (transient choked under-expanded blowdown; Abel–Noble H2 covolume `b = 7.69e-3 m^3/kg`).
- **Orientations & Diagnostics**: Horizontal (`J90-1p` Tests T9, T10; `J90-2p` Test T13) and `45 deg` downward oblique jets inside a steel-walled enclosure whose walls act as plate thermometers, supplemented by `JETFLUXMETER` and `SIDEFLUXMETER` total & radiative heat flux sensors.
- **Digitized Experimental Curves (`Slides 39, 42, 44, 46`)**:
  - Peak blowdown mass flow rate: `13.6 kg/min` (`0.227 kg/s`, ~`27.2 MW`) in Test T9 and `13.9 kg/min` (`0.232 kg/s`, ~`27.8 MW`) in Test T10 at `t ~ 5 s`, decaying exponentially to `0.18 kg/min` (`0.003 kg/s`) at `t = 120 s`.
  - Test T9/T10 (`J90-1p`): `SIDEFLUXMETERr` initial spike `40–58 kW/m^2` and sustained `25–32 kW/m^2` (`5–30 s`); `SIDEFLUXMETERt` `12–23 kW/m^2`; `JETFLUXMETERr` `11–30 kW/m^2`.
  - Test T13 (`J90-2p`, direct wall impingement): `JETFLUXMETERt` peaks at `67 kW/m^2` (`42 kW/m^2` at 20 s), `SIDEFLUXMETERt` peaks at `80–100 kW/m^2`.
- **Companion Steady Benchmark (`Slide 12`, Ekoto et al. 2014 GL H2 Jet)**: Flame 1 = `17.4 m` length, `4.7 kW/m^2`; Flame 2 = `45.9 m` length, `23.9 kW/m^2`.
