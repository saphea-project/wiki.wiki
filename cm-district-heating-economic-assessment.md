---
title: "CM: District Heating Economic Assessment"
---


## Introduction

This calculation module enables users to identify potential district heating (DH) areas through a GIS-based method focused on estimating heat distribution costs. The core functionality is based on heat demand and gross floor area density maps, available for both base and target years.

Users can either rely on the default datasets provided by the toolbox—such as the [heat demand density map](https://gitlab.com/hotmaps/heat/heat_tot_curr_density) and the [gross floor area density map](https://gitlab.com/hotmaps/gfa_tot_curr_density)—or upload their own layers via their account.

The tool estimates DH potential by conducting sensitivity analyses on heat demand densities under user-defined conditions, such as grid cost ceiling, depreciation time, market shares in DH areas, and interest rate. Based on these inputs, the tool generates GIS layers that indicate areas suitable for DH development, accompanied by key output indicators such as heat distribution costs, trench length, and potential DH zones.

This module supports planners and analysts in evaluating how various assumptions impact the feasibility and expansion of district heating networks.

**[Go To Top](#top)**

## Input

The module requires a combination of user-defined parameters and geospatial input layers. These inputs guide the calculation of district heating potential and associated costs.

### Input Parameters

- Country – Default construction cost constant and coefficient
- First year of investment
- Last year of investment
- Current DH market share in DH areas [%]
- Expected DH market share in DH areas at the end of the investment period [%]
- Minimum heat demand to be supplied to DH areas by DH system at the end of the investment period [GWh]
- Minimum heat demand in each hectare of DH areas at the target year [MWh]
- DH grid cost ceiling [EUR/MWh]
- Depreciation time [years]
- Discount rate [%]
- Maximum allowed trench length constructed additionally per year [km/year]
- Existing trench length [km] – Required if annual trench expansion is limited
- Use country-specific construction cost values? – If not, provide:
- Construction cost constant [EUR/m]
- Construction cost coefficient [EUR/m²]

### Input Layers

- Heat density map (base and target years)
- Gross floor area density map (base year)

Default maps provided in the toolbox or user-uploaded datasets. Custom, uploaded maps can also be used in the CM: 

- in raster format (*.tif)
- with 1-hectare resolution
- with units: MWh/(ha·a) for heat demand, m²/ha for gross floor area density

## Output

The module generates several key indicators and one output layer to visualise potential district heating zones and evaluate cost-effectiveness.

### Output Indicators
Total heat demand in the selected region:

- First year of investment [GWh]
- Last year of investment [GWh]

Total DH potential in the selected region:

- First year of investment [GWh]
- Last year of investment [GWh]

Cost-related indicators:

- Absolute DH grid costs at the start year [Mio. EUR]
- DH grid costs per unit of energy [EUR/MWh]
- DH distribution pipe costs per unit of energy [EUR/MWh]
- DH service pipe costs per unit of energy [EUR/MWh]
- DH distribution pipe costs per meter of trench [EUR/m]
- DH service pipe costs per meter of trench [EUR/m]

Infrastructure indicators:

- Total distribution pipe trench length [km]
- Total service pipe trench length [km]
- Total number of coherent DH areas

### Output Layer

Potential DH areas – Delivered as a shapefile containing calculated indicators for each coherent area.

**[Go To Top](#top)**


## Method

This section provides a brief overview of the methodology used in the calculation module. For a detailed explanation, including the mathematical formulations, please refer to the open-access [journal article](https://doi.org/10.1016/j.apenergy.2023.122154) that describes the full methodology.

The goal of the module is to identify regions where district heating (DH) systems can be implemented without exceeding a user-defined average heat distribution cost (in EUR/MWh). The process is outlined in the [Figure - Overview of the DH area identification procedure](https://github.com/user-attachments/assets/07896788-59ba-470b-9a67-f1efd1f9fc11) 

The aim of the calculation module is to find regions in which DH systems can be built without exceeding a user-defined average heat distribution costs in EUR/MWh. The procedure is illustrated in the following flowchart [[2](https://citiwatts.github.io/wiki/heat-cm-district-heating-potential-economic-assessment/#references)]. The procedure starts with removing all hectare cells with low annual heat demand. Subsequently, coherent areas are identified, and the average heat distribution cost in each coherent area is calculated and compared with the predefined cost ceiling. If the condition is fulfilled, the coherent area is saved and the calculation continues for the remaining areas with higher pixel threshold (+10 MWh for each loop). If conditions on annual grid expansion are defined as well, it will be checked once DH areas are identified. In case the condition is not fulfilled, the whole calculation is repeated with a higher pixel threshold. The calculation continues until all requirements are fulfilled.

***Figure - Overview of the DH area identification procedure***
![image](https://github.com/user-attachments/assets/07896788-59ba-470b-9a67-f1efd1f9fc11)

**Ref.:** [[2](https://citiwatts.github.io/wiki/heat-cm-district-heating-potential-economic-assessment/#references)]

**[Go To Top](#top)**

## GitHub Repository Of This Calculation Module
[Here](https://vlhtuleap.hevs.ch/plugins/git/git-eranet/dh_economic_assessment) you get the bleeding-edge development for this calculation module.

**[Go To Top](#top)**

## Sample Run
To run the calculation module, select the city of **Offenbach am Main** in Germany. Use the navigation bar to quickly zoom into the city. Use the boundary selection at the LAU2 level.


![image](https://github.com/user-attachments/assets/4f991c10-4499-4cc9-8a04-01289a9d543a)

Go the to calculation module tab and select the CM "district heating potential economic assessment with temperature levels". Below you find the list of the input parameters that you can enter. As input layers, we use the default layers. However, it is possible to use your own layers from the user account if you have such layers. Furthermore, it is possible to use CM "Scale heat and cool density maps" or CM "Demand projection" to calculate future heat demand densities. 


Parameter | Unit | Value
-- | -- | --
Country - Construction cost constant and coefficient | - | DE: (349, 4273)
First year of investment | - | 2025
Last year of investment | - | 2045
Current DH market share in DH areas | % | 30
Expected DH market share in DH areas at the end of the investment period | % | 60
Min. heat demand to be supplied to DH areas by DH system at the end of the investment period | GWh | 3
Min. heat demand in each hectare of DH areas at the target year. Change if it's absolutely necessary. | MWh | 20
DH grid cost ceiling - Avg. DH grid cost in a DH area may not exceed this value | - | 45
Depreciation time | years | 30
Discount rate | % | 4
Max. allowed   trench length constructed additionally per year | km | 100000000
Existing trench length. Accurate value is required if annual additional trench length should be limited. | km | 100000000
Use country-specific construction cost values? If not, provide them separately under the   BASIC INPUTS. | - | Yes


Run the calculation module and wait until the calculation is over. Below you find the list of the indicators and identified DH areas.


indicator | value | unit
-- | -- | --
Country | DE | DE
Total demand in selected region in the   first year of investment | 982.41 | GWh
Total demand in selected region in the   last year of investment | 982.41 | GWh
Total DH potential in selected region in   the first year of investment | 293.54 | GWh
Total DH potential in selected region in   the last year of investment | 587.08 | GWh
Absolute DH grid costs at start year   (2025) | 346.3 | Mio. EUR
DH grid costs per unit of energy | 41.76 | EUR/MWh
DH distribution pipe costs per unit of   energy | 26.26 | EUR/MWh
DH service pipe costs per unit of energy | 15.5 | EUR/MWh
DH distribution pipe costs per meter of   trench | 723.42 | EUR/m
DH service pipe costs per meter of trench | 475.24 | EUR/m
Total distribution pipe trench length | 301.03 | km
Total service pipe trench length | 270.45 | km
Total number of coherent areas | 1 |  


![image](https://github.com/user-attachments/assets/f754c0da-be54-4712-8229-81a1beb1471f)




**[Go To Top](#top)**

## References

[1] Fallahnejad M, Kranzl L, Haas R, Hummel M, Müller A, García LS, et al. District heating potential in the EU-27: Evaluating the impacts of heat demand reduction and market share growth. Applied Energy 2024;353:122154. https://doi.org/10.1016/j.apenergy.2023.122154.

[2] Fallahnejad, M. (2024). Economic assessment of district heating grid infrastructure [Dissertation, Technische Universität Wien]. reposiTUm. https://doi.org/10.34726/hss.2024.125102

**[Go To Top](#top)**

## How To Cite

Mostafa Fallahnejad, in CITIWATTS-Wiki, CM District heating potential economic assessment

**[Go To Top](#top)**

## Authors And Reviewers

This page was written by Mostafa Fallahnejad ([e-think Energy Research](https://www.e-think.ac.at/mostafa-fallahnejad/))

**[Go To Top](#top)**

## License
Copyright © 2024-2025: Mostafa Fallahnejad

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

We would like to convey our deepest appreciation to the HORIZON Europe Actions [SAPHEA Project](https://www.saphea.eu/) (Grant Agreement number 101075510), which co-funded the present investigation.

**[Go To Top](#top)**