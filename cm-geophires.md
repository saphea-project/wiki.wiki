---
CM: SAPHEA Geophires
---

The SAPHEA GEOPHIRES calculation module (CM) is a component of the SAPHEA decision support toolbox, designed to facilitate the planning and implementation of geothermal district heating and cooling (geoHC) networks across Europe. It integrates the GEOPHIRES (GEOthermal energy for Production of Heat and electricity Economically Simulated) techno-economic simulation tool into the SAPHEA platform, enabling comprehensive assessments of geothermal energy projects.

**[Go To Top](#top)**

## Overview

GEOPHIRES is a simulation tool that models geothermal systems, estimating parameters such as capital and operational costs, energy production, and levelized cost of energy. Within the SAPHEA toolbox, GEOPHIRES has been adapted to:​

[//]: # (- Integrate with the Hotmaps platform, allowing users to select geographic areas and automatically populate input parameters based on spatial data.​)
- Simulate the **direct use of hydro-geothermal** for District heating.
- Integrate with the Hotmaps platform, allowing users to populate input parameters easily through a user interface.​
- Provide outputs in various formats, including indicators, diagrams, and GIS layers, to support decision-making processes.​
- Facilitate scenario analyses by enabling users to adjust parameters and assess different development options for geoHC networks.

**[Go To Top](#top)**

## Inputs of the CM

### Inputs
- Reservoir Depth: Depth of the geothermal reservoir (km).​
- Gradient: Temperature gradient with depth in the hydrothermal reservoir (°C/km).​
- Number of Production Wells: Number of identical production wells.​
- Number of Injection Wells: Number of identical injection wells.​
- Production Flow Rate per Well: Geofluid flow rate per production well (kg/s).​
- Injection Temperature: Constant geofluid injection temperature at injection wellhead (°C).

### Basic Inputs
- Productivity Index: Ratio of production well flow rate over inflow pressure drop (kg/s/bar).​
- Injectivity Index: Ratio of injection well flow rate over outflow pressure drop (kg/s/bar).​
- Surface Temperature: Surface temperature used for calculating bottom-hole temperature (°C).​
- End-Use Efficiency Factor: Constant thermal efficiency of the direct-use application.​
- Utilization Factor: Ratio of the time the plant is running in normal production in a 1-year time period.​
- Plant Lifetime: Lifetime of the geothermal plant (years).​
- EUR to USD Exchange Rate: Conversion rate from EUR to USD.​
- Discount Rate: Discount rate used for LCOH calculation.​

### Advanced Inputs
- Reservoir Stimulation Capital Cost Adjustment Factor: Multiplier for built-in reservoir stimulation capital cost correlation.​
- Surface Plant Capital Cost Adjustment Factor: Multiplier for built-in surface plant capital cost correlation.​
- Field Gathering System Capital Cost Adjustment Factor: Multiplier for built-in field gathering system capital cost correlation.​
- Exploration Capital Cost Adjustment Factor: Multiplier for built-in exploration capital cost correlation.​
- Wellfield O&M Cost Adjustment Factor: Multiplier for built-in wellfield O&M cost correlation.​
- Surface Plant O&M Cost Adjustment Factor: Multiplier for built-in surface plant O&M cost correlation.​
- Water Cost Adjustment Factor: Multiplier for built-in make-up water cost correlation.​
- Electricity Rate: Price of electricity to calculate pumping costs (EUR/kWh).

**[Go To Top](#top)**

## Outputs of the CM
Upon completion of a simulation, the SAPHEA GEOPHIRES module generates a comprehensive set of outputs that provide insights into the technical and economic performance of the geothermal system. These outputs are accessible through the SAPHEA platform and are also available for download in various formats.

### Platform Indicators
Within the SAPHEA platform, key performance indicators (KPIs) are presented to offer a quick overview of the simulation results:
- **LCOH in EUR/MWh_th**:  
  Levelized Cost of Heat, representing the average cost per megawatt-hour of thermal energy produced over the system's lifetime.
- **Drilling and completion costs in MEUR**:  
  Total capital expenditure associated with drilling and completing all production and injection wells.
- **Drilling and completion costs per well in MEUR**:  
  Average cost for drilling and completing a single well, providing insight into individual well investments.
- **Stimulation costs in MEUR**:  
  Costs related to enhancing the permeability of the reservoir, typically through hydraulic stimulation techniques.
- **Surface power plant costs in MEUR**  
  Capital costs for constructing the surface facilities required for energy conversion and distribution.
- **Field gathering system costs in MEUR**:  
  Expenses associated with the network of pipelines and equipment that transport geothermal fluids between wells and the surface plant.
- **Total surface equipment costs in MEUR**:  
  Aggregate costs encompassing all surface installations, including the power plant and gathering systems.
- **Exploration costs in MEUR**:  
  Investments made in geological surveys, drilling exploratory wells, and other activities to assess the geothermal resource.
- **Total capital costs in MEUR**:  
  The sum of all upfront investments required to develop the geothermal project, combining drilling, stimulation, surface equipment, and exploration costs.
- **Wellfield O&M costs in MEUR/yr**:  
  Annual operation and maintenance expenses for the wellfield, including routine inspections, repairs, and monitoring.
- **Surface plant O&M costs in MEUR/yr**:  
  Yearly costs for operating and maintaining the surface power plant facilities.
- **Make-Up water O&M costs in MEUR/yr**:  
  Operational costs associated with sourcing and managing additional water required to compensate for losses in the system.
- **Average annual pumping costs in MEUR/yr**:  
  Yearly expenses for the energy consumed by pumps to circulate geothermal fluids through the system.
- **Total operating and maintenance costs in MEUR/yr**:  
  Combined annual O&M costs, providing a comprehensive view of the recurring expenses of the geothermal operation.
- **Bottom-hole temperature in °C**:  
  The temperature at the bottom of the production wells, indicates the quality of the thermal resource.
- **Average production well temperature drop in °C**:  
  The average decrease in temperature of the geothermal fluid as it travels from the reservoir to the surface, affecting energy conversion efficiency.
- **Average pumping power in MW_e**:  
  Mean electrical power required to operate the pumps, reflecting the energy input needed for fluid circulation.
- **Plant outlet pressure in kPa**:  
  The pressure of the geothermal fluid as it exits the surface plant, relevant for system design and safety considerations.

**[Go To Top](#top)**

### Additional Output Files

Beyond the platform indicators, the module generates supplementary output files that provide detailed information for further analysis:

- **Text Report (`.txt`)**  
  A comprehensive textual summary of the simulation inputs and outputs, including detailed breakdowns of costs, production figures, and economic metrics.

- **Excel Report (`.xlsx`)**  
  A structured spreadsheet containing all relevant data, facilitating further analysis, visualisation, and integration with other tools.

These reports encompass detailed information such as:

- **Input Parameters**  
  All user-defined and default input values used in the simulation.

- **Production Profiles**  
  Time-series data of heat production, reservoir temperatures, and flow rates.

- **Cost Breakdown**  
  Detailed CAPEX and OPEX components, including drilling, surface plant, and infrastructure costs.

- **Economic Analysis**  
  Calculation of Levelised Cost of Heat.

**[Go To Top](#top)**

## Repository of the calculation module

You can access the open-source code for this calculation module [here](https://vlhtuleap.hevs.ch/plugins/git/saphea/saphea_geophires).

**[Go To Top](#top)**

## How To Cite

Ali Kök, in SAPHEA-Wiki, CM SAPHEA GEOPHRIES.

**[Go To Top](#top)**

## Authors And Reviewers

This page is written by Ali Kök [EEG-TU Wien](https://eeg.tuwien.ac.at/).

This page is reviewed by Ardak Akhatova [e-think](https://www.e-think.ac.at/).

**[Go To Top](#top)**

## License

Copyright © 2025: Ali Kök

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

We would like to convey our deepest appreciation to the HORIZON Europe Actions [SAPHEA Project](https://www.saphea.eu/) (Grant Agreement number 101075510), which co-funded the present investigation.

**[Go To Top](#top)**
