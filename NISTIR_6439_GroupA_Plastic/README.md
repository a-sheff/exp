# NISTIR 6439 Reduced-Scale Group A Plastic Rack-Storage Suppression (`NISTIR_6439_GroupA_Plastic`)

Class `(a)` primary-source experimental datasets from A. Hamins and K. McGrattan, *Reduced-Scale Experiments to Characterize the Suppression of Rack-Storage Commodity Fires*, NISTIR 6439, National Institute of Standards and Technology, Gaithersburg, MD, November 1999 (`exp/raw_sources/trackC_Hamins_McGrattan_NISTIR_6439.pdf`):

1. **`NISTIR_6439_Suppression_Summary.csv`** (`19` rows):
   - Verbatim Table 4 (PDF p. 15 / Report p. 13) covering all 19 four-box (`2` stacks × `2` tiers of `0.53 m × 0.53 m × 0.53 m` Group A 125-cell polystyrene-cup cartons separated by a `0.15 m` central flue; `40 kW` 30-s propane flue igniter; 4 overhead spray nozzles `0.30 m` above top cartons on a `0.60 m` square covering `1.49 m^2`) suppression tests (`Tests 1–19`), plus Eq. (11) suppression/regrowth fit parameters $(k_1, k_2)$ from Fig. 15 (PDF p. 34).

2. **`NISTIR_6439_Cone_50kW_SingleCell_HRR.csv`** (`63` rows):
   - Digitized at 600 dpi from Fig. 5 (PDF p. 24): `50 kW/m^2` Cone Calorimeter single-cell (`0.011025 m^2`) replicate tests `T7489` and `T7490` showing outer corrugated wall peak (`~450–485 kW/m^2`), char dip (`~170 kW/m^2`), and inner PS-cup breach plateau (`~340–440 kW/m^2`).

3. **`NISTIR_6439_SingleBox_FreeBurn_HRR_and_ChiR.csv`** (`66` rows):
   - Digitized at 600 dpi from Fig. 8 (PDF p. 27) and Fig. 9 (PDF p. 28): single `0.53 m` Group A plastic carton free-burn HRR (`kW`), radiative heat output (`kW`), and radiative fraction transition $\chi_R(t)$ rising from `0.20` (corrugated carton shell, `t = 120–135 s`) to `0.44–0.52` (breached burning polystyrene cups, `t = 185–310 s`).

4. **`NISTIR_6439_4Box_Dry_and_Wet_Suppression_HRR.csv`** (`59` rows):
   - Digitized at 600 dpi from Fig. 14 (PDF p. 33, `Tests 1 & 2` free-burn up to `1050–1200 kW`), Fig. 13 (PDF p. 32, `Test 3` high-flux `0.28 kg/(m^2·s)` rapid suppression at `t = 65 s`), and Fig. 15 (PDF p. 34, normalized suppression and post-delamination regrowth curves $\dot{Q}^*(t)/\dot{Q}_o(t)$ for `Tests 9, 10, 14, 15, 18, 19`).
