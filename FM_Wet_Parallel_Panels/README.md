# FM Global Wet & Dry Corrugated Parallel Panels (`FM_Wet_Parallel_Panels`)

Class `(a)` primary-source experimental datasets for upward flame spread and top-edge water-film suppression over vertical tri-wall corrugated paperboard parallel panels:

1. **`FM_Wet_Parallel_Panels_Summary.csv`** (`10` rows):
   - Primary source: J. de Vries, Y. Xin, and K. Meredith, "An Experimental Study of Fire Suppression Physics for Sprinkler Protection," *Fire Safety Science* 10:429–442 (2011), DOI `10.3801/IAFSS.FSS.10-429` (`exp/raw_sources/trackC_deVries_Xin_Meredith_2011_IAFSS10_WetParallelPanels.pdf`, PDF p. 12, Fig. 10).
   - Geometry: Two `2.44 m` high × `0.61 m` wide tri-wall corrugated cardboard (`AAA` flutes, `1.9 kg/m^2`) panels separated by a `0.31 m` gap above a `60 kW` propane sand burner, with top-edge perforated-tube water applicators (`0.00` to `13.45 g/s` per panel).
   - Measurements: Net panel peak chemical HRR (`Exp_Net_Panel_Max_HRR_kW`, CO2/CO calorimetry with `60 kW` propane burner subtracted) and net panel heat released over `0–100 s` (`Exp_Net_Panel_Heat_100s_kJ`).

2. **`FM_Single_Wall_DrySpot_Critical_Flow.csv`** (`13` rows):
   - Primary source: de Vries, Xin, and Meredith (2011), PDF p. 9, Fig. 7.
   - Geometry: `0.46 m` wide vertical heated plate (`3.8` to `45.5 kW/m^2` incident radiant heat flux) with top-edge falling water film; reports critical water flow rate (`g/s`) and wetting rate per unit width $\Gamma_{\mathrm{crit}}$ (`kg/(m·s)`) at onset of dry patches/rivulets.

3. **`FM_Parallel_Panels_TriWall_Dry_HRR_TimeSeries.csv`** (`30` rows) & **`FM_Parallel_Panels_TriWall_HeatFlux_TimeSeries.csv`** (`23` rows):
   - Primary source: M. M. Khan, K. Jamison, and J. L. de Ris, "Upward Fire Growth over Thermally Thin Corrugated Paperboard," *Fire Safety Science* 10:513–526 (2011), DOI `10.3801/IAFSS.FSS.10-513` (`exp/raw_sources/trackC_Khan_Jamison_deRis_2011_IAFSS10_CorrugatedParallelPanels.pdf`, PDF pp. 10–11, Figs. 6–7; FPA material properties in Tables 1–3, PDF pp. 8–10).
