# VTT Technology 54 Water-Mist Nozzles & VINNOVA Obstructed 1 m^2 Heptane Pool Enclosure

- **Primary Source**: J. Vaari, S. Hostikka, T. Sikanen & A. Paajanen, *Numerical simulations on the performance of water-based fire suppression systems*, VTT Technology 54, Espoo, Finland, 2012, 144 pp., ISBN 978-951-38-7882-5 (`exp/raw_sources/VTT_T54_2012.pdf`).
- **URL**: https://publications.vtt.fi/pdf/technology/2012/T54.pdf
- **CSV Format**: 1-row header (`col_name_row=1`, `data_row=2`).

## Key Geometry, Boundary Conditions & Benchmarks
- **Nozzle PDA/DI Characterization (`Tables 1, 2, 4`, pp. 11, 22)**: Single-orifice LN-2 (hollow-cone 74 deg, 2.0 MPa, `dm = 72 um`, `gamma = 2.1`) and Marioff high-pressure nozzles A, B, C (full-cone 30 deg, 7.0 MPa, `K = 0.20, 0.433, 0.767 lpm/bar^0.5`, `dm = 83, 79, 102 um`, `gamma = 2.9, 2.26, 2.59`, `sigma = 0.4, 0.5, 0.52`), plus 5 multi-orifice spray heads SH1–SH5.
- **VINNOVA Enclosed Obstructed Pool Fire (`Section 5.4.2`, Figs. 53–57, pp. 94–99)**:
  - Enclosure: `8.0 m x 12.5 m x 5.0 m` (`500 m^3`), vents closed (pressure relief only).
  - Fire: Circular heptane pool `D = 1.12 m` (`A = 1.0 m^2`), 50 L heptane on 50 L water bed, `150 mm` freeboard, nominal `2.0 MW`, centrally placed on floor scale, obstructed by `2.0 m x 2.0 m x 4 mm` steel plate at `z = 1.0 m`.
  - Mist System: 4 ceiling-mounted Marioff HI-FOG 1000 spray heads at `70 bar` (`15 L/min` each, `5.0 m` longitudinal x `2.5 m` transverse spacing), activated after `30 s` pre-burn.
  - Exact vector-extracted experimental curves (`Figs. 53, 56, 57`): transient spray-turbulence MLR spike to `0.0664 kg/s` (~2.96 MW) at `t = 50 s`, gradual radiant-attenuation decay to extinguishment at `t = 205 s`; avg gas temp rises from `21.4 C` to `80.1 C` at `128 s`; dry O2 drops `0.2095 -> 0.1665`, CO2 rises `0.0004 -> 0.0283`. Reproducing the slow MLR decay in FDS required coupling `CFT = 1500 C` with CO chemistry enabled (`no-CO` extinguished unrealistically fast).
- **Cup-Burner MEC (`Table 13`, pp. 86–87)**: CH4 & n-C7H16 minimum extinguishing concentrations across He, Ar, N2, H2O, CO2, CHF3, C2HF5, C6F14.
