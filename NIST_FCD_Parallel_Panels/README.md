# NIST Fire Calorimetry Database (FCD) — Vertical Upward Flamespread on Parallel Panels

- **Primary Source**: NIST Fire Calorimetry Database (FCD), DOI: `10.18434/mds2-2314`, Portal: https://www.nist.gov/el/fcd/vertical-upward-flamespread-parallel-panels (NIST TN 2077 calorimetry methodology, 50 kW – 20 MW hoods).
- **Procured Data**:
  - Full 69-experiment catalog scraped from the NIST FCD Parallel Panels portal (`NIST_FCD_parallel_panels_catalog.csv`) + PDR RMM JSON metadata (`exp/raw_sources/NIST_FCD_mds2-2314.json`).
  - Four representative full-resolution 1 Hz raw NIST S3 telemetry CSVs (`*_raw.csv`) AND Hasenheide-protocol 10-second smoothed CSVs (`*_10s.csv`) spanning thermoplastics, flame-retarded polymers, wire/cable insulation, and charring wood composites:
    1. `Test1_PMMA_R1` (PMMA): Peak HRR = `2,540.2 kW` @ `743 s`, THR = `511.86 MJ`, Peak Rad Flux = `4.87 kW/m^2`, Peak Ksmoke = `0.390 1/m`.
    2. `Test11_PVC_R1` (PVC): Peak HRR = `163.2 kW` @ `715 s`, THR = `150.07 MJ`, Peak Rad Flux = `0.63 kW/m^2`, Peak Ksmoke = `1.010 1/m`.
    3. `Test18_XLPE2_R1` (XLPE2): Peak HRR = `3,992.3 kW` @ `84 s`, THR = `103.91 MJ`, Peak Rad Flux = `6.76 kW/m^2`, Peak Ksmoke = `1.357 1/m`.
    4. `Test20_OSB_R1` (OSB): Peak HRR = `621.8 kW` @ `221 s`, THR = `275.02 MJ`, Peak Rad Flux = `1.28 kW/m^2`, Peak Ksmoke = `0.073 1/m`.
- **Standard Geometry**: Two vertical parallel panels (`2.44 m` tall x `0.61 m` wide, spaced `0.30 m` apart) ignited at base by `60 kW` propane line burner.
