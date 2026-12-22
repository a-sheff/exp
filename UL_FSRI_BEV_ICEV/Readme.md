## Measurement data from full-scale fire experiments of battery electric vehicles and internal combustion engine vehicles

This dataset is associated with the FSRI study of full-scale fires in internal combustion engine and electric vehicles. Additional information can be found at [FSRI.org](https://fsri.org/research/fire-safety-batteries-and-electric-vehicles).


[Nathaniel G. Sauer](https://orcid.org/0000-0002-1505-324X): Conceptualization, methodology, software, investigation, data collection, data curation, writing, original draft preparation.  
[Matthew J. DiDomizio](https://orcid.org/0000-0002-0472-4722): Conceptualization, methodology, software, investigation, data collection, data curation, writing, original draft preparation.  
[Richard M. Kesler](https://orcid.org/0000-0003-0446-3136): Conceptualization, methodology, investigation, data collection, data curation, writing, original draft preparation.  
[Shruti Ghanekar](https://orcid.org/0000-0003-1191-576X): Conceptualization, methodology, software, investigation, data collection, data curation, writing, original draft preparation.  
[Parham Dehghani](https://orcid.org/0000-0001-5100-4712): Conceptualization, methodology, software, data curation, writing, original draft preparation.  
[Gavin P. Horn](https://orcid.org/0000-0002-4364-9673): Conceptualization, methodology, investigation, data collection, data curation, supervision.  
[Adam Barowy](https://orcid.org/0000-0001-5448-4037): Conceptualization, methodology, investigation, resources, data collection, writing, supervision, original draft preparation.  

## Introduction

This dataset contains the following data acquired over 18 full-scale vehicle tests: time-series temperature, time-series heat flux, spatial time-series heat flux, time-series Fourier Transform Infrared (FTIR) Spectrometer gas composition, and targeted gas species sampling analysis.

***Laboratory Setup***
Experiments were conducted in an indoor laboratory space having a footprint of 33 m by 33 m. The vehicles were centered under a movable ceiling that measured 30 m by 30 m and was positioned 9.1 m above grade. An exhaust duct was located above the movable ceiling, and a flow rate of 28.3 m^3/s was maintained throughout each experiment. Vehicles were positioned inside of a steel pan having inside dimensions of 2.44 m wide by 4.88 m long, with a lip height of 0.17 m. The pan was leveled on four platform scales such that the lip was 0.56 m above grade.

***Basic Experimental Procedure***
Following at least 2 minutes of background data collection a burner was used to heat and ignite the vehicles from underneath. In electric vehicles (EVs) the burner was placed centered below the battery pack. In internal combustion engine vehicles (ICEVs) the burner was placed below the engine compartment. The burner was started at a nominal heat release rate of 30 kW, and increased by 5 kW if temperatures stabilized and spreading fire was not observed.  

***Free Burn Experiments***
9 of 18 experiments were freeburn experiments, in which the vehicles were allowed to burn to completion with no intervention. In one instance (E-TM-F) the effluent overcame the buildings exhaust capacity, and the test was terminated by water suppression.

***Water Suppression Experiments***
5 of 18 experiments consisted of water suppression experiments. In the water suppression experiments the fire was allowed to spread to the vehicle cabin and spread to involve the battery pack. Following the occurrence of thermal runaway, the fire was allowed to burn for 6 minutes before suppression, to replicate a standard response time objective. After 10 minutes the vehicle was lifted on one side using powered equipment to provide direct hose stream access to the battery pack. From this point suppression continued until all visible flaming ceased. In one suppression experiment an encapsulator agent was added to the water using an eductor at approximately 3% by volume. Firefighting operations were conducted with a standard firefighting combination nozzle designed to flow 568 L/min (150 gal/min) at 3.45 bar (50.0 psi). 

***Blanket Suppression Experiments***
The remaining 4 of 18 experiments involved using a fire blanket designed for suppressing vehicle fires. In two experiments the blankets were used alone without water, and in 2 other experiments water was used to aid suppression efforts. In the blanket-only experiments the fire was allowed to progress identically to the procedure used in the water suppression experiments. After 6 minutes of fire spread, the blanket was deployed using the procedures recommended by the manufacturer. After the blanket was deployed and firefighters safely away from the vehicle, a cable and pulley were attached to one corner of the blanket, allowing one corner to be remotely lifted to investigate the sensitivity of vehicle and accumulated flammable gas re-ignition when introducing ambient air to simulate inspecting fire conditions or insertion of under-vehicle nozzles. The blanket was lifted multiple times, from several minutes to tens of minutes after deployment. Blanket experiments with water suppression entailed the same 6 minutes of allowed fire spread time, after which the standard hand nozzle was used to briefly suppress the cabin fire. Following this, the blanket was then applied with the same procedures recommended by the manufacturer. An EV-specific upward-spraying nozzle was then installed under the blanket and beneath the vehicle battery pack. Once firefighters were safely away from the vehicle, water flow was initiated through this nozzle. The nozzle was operated at the manufacturer specified 6.9 bar (100 psi) to supply a flow rate of 568 L/min (150 gal/min). Nozzle flow was started and stopped, and the blanket was partially lifted multiple times to investigate impact on battery cooling and smoke flammability, respectively. 


## Test Summary

*Table 1: Test Summary*


```text
Code     Vehicle type  Year  Make     Model               Type
---------------------------------------------------------------
G-HK-F   ICEV           2020  Hyundai  Kona SEL            Free burn
E-CB-F   EV             2021  Chevy    Bolt EV LT          Free burn
E-NL-F   EV             2019  Nissan   Leaf S              Free burn
E-HI-F   EV             2019  Hyundai  Ioniq Limited       Free burn
E-TM-F   EV             2022  Tesla    Model 3 Long Range  Free burn
E-FM-F   EV             2022  Ford     Mustang Mach E GT   Free burn
E-HK-F   EV             2020  Hyundai  Kona SEL            Free burn
G-HK-F2  ICEV           2020  Hyundai  Kona SEL            Free burn
G-TR-F   ICEV           2019  Toyota   RAV4 XLE AWD        Free burn
E-HK-S   EV             2019  Hyundai  Kona SEL            Suppression
E-CB-S   EV             2021  Chevy    Bolt EV LT          Suppression
E-TM-S   EV             2021  Tesla    Model 3 Long Range  Suppression
E-FM-S   EV             2022  Ford     Mustang Mach E GT   Suppression
E-FM-B   EV             2022  Ford     Mustang Mach E GT   Blanket
E-TM-B   EV             2022  Tesla    Model 3 Long Range  Blanket
E-FM-SA  EV             2022  Ford     Mustang Mach E GT   Suppression(a)
E-FM-BS  EV             2021  Ford     Mustang Mach E GT   Blanket(b)
E-TM-BS  EV             2022  Tesla    Model 3 Long Range  Blanket(b)

(a) Suppression experiment with encapsulator agent  
(b) Blanket experiments with water suppression
```


## Repository Structure

The repository contains several subdirectories and file types. There are five files in the root directory which contain information pertinent to the entire dataset.

#### Root Files

- **`readme.md`**
    Contains information about the data repository and experiments.

- **`readme.pdf`**
    Identical pdf copy of the `readme.md` file.

- **`instrumentation.pdf`**
    Plan view of the laboratory space and instrumentation used in most experiments (see below).

- **`instrumentation.csv`** 
    Details of the instrumentation used in each experiment.

- **`vehicle_info.md`**  
    Details of the vehicles used in each experiment.

#### Experiment Directories

There are 18 zip files (one per experiment) that contain the datasets for each experiment. The name of each zip file (subfolder) corresponds to the experiment ID in Table 1.  

> **Note:** Some datasets are only present for a subset of experiments, depending on the objectives and instrumentation used in the experiment.  For example, the mass-loss load cells were not used during suppression experiments, therefore mass data is not present for these experiments. Details of the instruments used in each experiment are included in `instrumentation.csv`. 


- **`information.md`**  
  A plain-text file containing general information about the experiment, including details of the vehicle and initiating fire.
<br>

- **`events.csv`**  
  A comma-separated value (CSV) file where:  
  &nbsp;&nbsp;• Col 1: description of the event  
  &nbsp;&nbsp;• Col 2: time of the event (format `hh:mm:ss`)  

  All time-series data are shifted relative to ignition in this file, where ignition is set at *t = 0 s*.
<br>

- **`data_timeseries.csv`**  
  Contains time-series measurements:  
  &nbsp;&nbsp;• Col 1: time stamp (shifted relative to ignition)  
  &nbsp;&nbsp;• Remaining columns: sensor readings including heat-flux gauges, thermocouples, flow meters, water-additive load cell, and mass-flow controller.
<br>

- **`data_massloss.csv`**  
  Contains vehicle mass data:  
  &nbsp;&nbsp;• Col 1: time step  
  &nbsp;&nbsp;• Col 2: total mass  
  &nbsp;&nbsp;• Col 3: calculated mass-loss rate  
  &nbsp;&nbsp;• Col 4: calculated heat-release rate.
<br>

- **`data_heatflux.zip`**  
  A ZIP archive containing 12 HDF5 files (readable via Python `h5py`).  
  Six files (`T_XX`) record temperature and six files (`HF_XX`) record incident radiative heat flux to plate sensors located along the driver and passenger sides of the vehicle. Here “XX” indicates the panel position:  
  `DF`, `DM`, `DR`, `PF`, `PM`, `PR`: driver(D)/passenger(P) & front(F)/middle(M)/rear(R) plate sensor.
<br>

- **`data_ftir.zip`**  
  A ZIP archive containing FTIR gas-spectra data:  
  &nbsp;&nbsp;a) `Info-file.txt`: FTIR parameters  
  &nbsp;&nbsp;b) log file: gas cell pressure in hectopascal (hPa) and temperature (K) vs time after ignition  
  &nbsp;&nbsp;c) `Spectra/`: Subdirectory containing CSV files with columns:  
  &nbsp;&nbsp;&nbsp;&nbsp;• 1 = wavenumber (cm⁻¹)  
  &nbsp;&nbsp;&nbsp;&nbsp;• 2 = transmitted intensity  
  File names follow the format `data_point_after_burner_ignition_(timestamp)`  
  where the timestamp is `yyyy_mm_dd_hr_mm_ss_sss` (milliseconds = `sss`).
<br>

- **`Cabin Fluoride Filter Results.pdf`**  
  A report containing analytical results for particulate fluoride and hydrofluoric acid collected from the vehicle cabin fluoride filter during the experiment.
<br>

- **`data_airsampling.csv`**  
  Summarizes compound masses from air samples:  
  &nbsp;&nbsp;• Col 1: test name  
  &nbsp;&nbsp;• Col 2: sampling location  
  &nbsp;&nbsp;• Cols 3-47: measured compound and unit  
  Mass values below detection limit are listed as: `"<LOD"`;  
  samples not collected are labeled `"NA"`.
<br>

- **`data_airsamplingtime.csv`**  
  Contains sampling-pump run times:  
  &nbsp;&nbsp;• Col 1: test name  
  &nbsp;&nbsp;• Col 2: sampling location  
  Each subsequent column lists pump duration (min).  
  Missing samples are labeled `"NA"`.

