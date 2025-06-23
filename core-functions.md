---
title: "Core Functions"
---

## Introduction

👉 [Click here to access the online tutorial on general functionalities of the SAPHEATool](https://youtu.be/4uT-coityzY?si=fq7H-NuC4kGUrUH8)

This page introduces the core tools and functionalities of the SAPHEA Tool for region selection, layer management, calculation and data visualization. It explains how to select territories at different scales, upload custom regions, and manage spatial data through raster and vector layers. Additionally, it covers the tools for downloading datasets, viewing symbology, and accessing detailed information about each data layer.

**[Go To Top](#top)**

## (Selection) Tools

You can choose the territorial scale that you want to analyze (NUTS regions or hectare level) or select a custom region (i.e. Hectare level). There are the following configurations for selection: 

- Create a custom square region
- Create a custom circle region
- Create a custom polygon region
- Upload a GeoJSON object to use a custom area selection (Hectare only)

[Figure Selection tool](#fig-selection-tool) shows the example of selecting a region by hectare using a circle selection tool. After selecting a working area, the information about it is demonstrated on a sidebar at the left of your screen. 

Two further functions are available on the ledt sidebar after selecting the working area:

- **Load Results**: shows further information on a sidebar to the right of your screen. 
- **Clear Zone**: deselects the previously selected regions.

***Figure Selection tool - example of using circle selection tool by hectare***

<a name="fig-selection-tool"></a>

![selection_tool](https://github.com/saphea-project/wiki/raw/main/assets/saphea_selection_hectare_circle.png)


**[Go To Top](#top)**


## Layers

By pressing the Layers button, a sidebar appears on the left side of the screen, displaying various types of layers available in the SAPHEA Tool.

There are two main categories of layers:

1. **Raster Layers** ([Figure Raster layer](#fig-raster-layers)) represent continuous data across a grid, including the data about:

    - Buildings
    - Renewable Energy Systems (RES) potential
    - Climate 

2.  **Calculation Module Layers** [Figure Calculation layer](#fig-calc-tools)) appear after running a calculation (in the Calclucation Module) and contain continuous data.

***Figure Raster layers***

<a name="fig-raster-layers"></a>

![selection_tool](https://github.com/saphea-project/wiki/raw/main/assets/saphea_layers.png)

***Figure Calculation layers***

<a name="fig-calc-tools"></a>

![selection_tool](https://github.com/saphea-project/wiki/raw/main/assets/saphea_calculation_layer.png)

Each layer comes with the following features ([Figure Layer features](#fig-layer-features)):

- **Layer legend**: Displays the legend of the layer.
- **Information**: Provides a link to the GitLab repository with more detailed information about the data.
- **Download Dataset**: Allows downloading the default dataset for the layer.
- **Download Layer**: Enables downloading the specific data of the selected layer.

***Figure Layer features***

<a name="fig-layer-features"></a>

![selection_tool](https://github.com/saphea-project/wiki/raw/main/assets/saphea_layer_features_annotated.png)


### Buildings

The following data layers related to Buildings are available in the SAPHEA Tool:
 
- Heat density total
- Heat density residential sector
- Heat density non-residential sector
- Cooling density total
- Gross floor area total
- Gross floor area residential
- Gross floor area non-residential
- Building volumes total
- Building volumes residential
- Building volumes non-residential
- Share of gross floor area - constructions before 1975
- Share of gross floor area - constructions between 1975 and 1990
- Share of gross floor area - constructions between 1990 and 2000
- Share of gross floor area - constructions between 2000 and 2014

### Industry

The following data layers related to Industry are available in the SAPHEA Tool:

- Industrial Sites Emissions
- Industria Sites Excess Heat

### R.E.S. Potential

The following data layers related to RES Potential are available in the SAPHEA Tool:

- Geothermal Potential Heat Conductivity


### Climate

The following Climate data layers are available in the SAPHEA Tool:

- Average temperature
- Cooling degree days
- Heating degree days
- Solar radiation
- Wind speed

### Geothermal

The following Geothermal data layers are available in the SAPHEA Tool:

- Cities with District Heating
- Cities with Geothermal District Heating
- Heat Flow Density in Europe
- Hot Sedimentary Aquifer Contour
- Hot Sedimentary Aquifer Fill
- Neogene Basins Contour
- Neogene Basins Fill
- Subsurface Temperature Isolines at 1000 m
- Subsurface Temperature Isolines at 2000 m
- Pan-European Temperature Distribution at 1000 m 
- Pan-European Temperature Distribution at 2000 m 

**[Go To Top](#top)**

## Calculation Modules

One of the core functions of this Tool is to calculate and visualize different indicators important for cooling planning. The calculation modules are structured into two main thematic categories:

1. District Heating (DH) Potential 
2. Geothermal Potential 

The CMs that are currently available for use are listed below (See [Figure Calculation Modules](#fig-calc-modules)). Their detailed descriptions are provided in the respective sections that can be accessed by clicking on the CM names.

1. District Heating Potential

    - [District Heating Potential Areas: User-Defined Thresholds](cm-district-heating-potential-areas.md)
    - [District Heating Potential: Economic Assessment](cm-district-heating-economic-assessment.md)
    - [District Heating Supply](cm-district-heating-supply.md)

2. Supply

    - [Shallow Geothermal Potential](cm-shallow-geothermal-potential.md)

3. Demand
    - [SAPHEA Geophires](cm-geophires.md)
    - [Large-Scale Geothermal Heat Pump (LSGEOHP)](cm-large-scale-geothermal-heat-pump.md)

***Figure Calculation Modules***

<a name="fig-calc-modules"></a>

![selection_tool](https://github.com/saphea-project/wiki/raw/main/assets/saphea_calculation_modules.png)


**[Go To Top](#top)**


## How To Cite

Ardak Akhatova in SAPHEA-Wiki, Core Functions.

**[Go To Top](#top)**

## Authors And Reviewers

This page was written by Ardak Akhatova [e-think](https://www.e-think.ac.at/).

This page was reviewed by Giulia Conforto [e-think](https://www.e-think.ac.at/).

**[Go To Top](#top)**

## License

Copyright © 2025: Ardak Akhatova

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

We would like to convey our deepest appreciation to the HORIZON Europe Actions [SAPHEA Project](https://www.saphea.eu/) (Grant Agreement number 101075510), which co-funded the present investigation.

**[Go To Top](#top)**