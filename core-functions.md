---
title: "Core Functions"
---

## Introduction

This page introduces the core tools and functionalities of the CoolLIFE Tool for region selection, layer management, calculation and data visualization. It explains how to select territories at different scales, upload custom regions, and manage spatial data through raster and vector layers. Additionally, it covers the tools for downloading datasets, viewing symbology, and accessing detailed information about each data layer.

**[Go To Top](#top)**

## (Selection) Tools

You can choose the territorial scale that you want to analyze (NUTS regions or hectare level) or select a custom region (i.e. Hectare level). There are the following configurations for selection: 

- Create a custom square region
- Create a custom circle region
- Create a custom polygon region
- Upload a GeoJSON object to use a custom area selection (Hectare only)

[Figure Selection tool](#fig-selection-tool) shows the example of selecting a region by hectare using a square selection tool. After selecting a working area, the information about it is demonstrated on a sidebar at the left of your screen. 

Two further functions are available on the ledt sidebar after selecting the working area:

- **Load Results**: shows further information on a sidebar to the right of your screen. 
- **Clear Zone**: deselects the previously selected regions.

***Figure Selection tool - example of using square selection tool by hectare***
<a name="fig-selection-tool"></a>
![selection_tool](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure8_selection_tool.png)


**[Go To Top](#top)**


## Layers

By pressing the Layers button, a sidebar appears on the left side of the screen, displaying various types of layers available in the CoolLIFE Tool.

There are two main categories of layers:

1. **Raster Layers** ([Figure Raster layer](#fig-raster-layers)) represent continuous data across a grid, including the data about:

    - Buildings
    - Renewable Energy Systems (RES) potential
    - Climate 

2.  **Calculation Module Layers** [Figure Calculation layer](#fig-calc-tools)) appear after running a calculation (in the Calclucation Module) and contain continuous data.

***Figure Raster layers***
<a name="fig-raster-layers"></a>
![selection_tool](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure9b_layers.png)

***Figure Calculation layers***
<a name="fig-calc-tools"></a>
![selection_tool](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure10_calculation_layer.png)

Each layer comes with the following features ([Figure Layer features](#fig-layer-features)):

- **Layer legend**: Displays the legend of the layer.
- **Information**: Provides a link to the GitLab repository with more detailed information about the data.
- **Download Dataset**: Allows downloading the default dataset for the layer.
- **Download Layer**: Enables downloading the specific data of the selected layer.

***Figure Layer features***
<a name="fig-layer-features"></a>
![selection_tool](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure11a_layer_features.png)


### Buildings

The following data layers related to Buildings are available in the CoolLIFE Tool:
 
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


### R.E.S. Potential

The following data layers related to RES Potential are available in the CoolLIFE Tool:

- Geothermal potential Heat Conductivity


### Climate

The following climate data layers are available in the CoolLIFE Tool:

- Average temperature
- Cooling degree days
- Heating degree days
- Solar radiation
- Wind speed

**[Go To Top](#top)**


## Calculation Modules

One of the core functions of this Tool is to calculate and visualize different indicators important for cooling planning. The calculation modules are structured into four main thematic categories:

1. District Heating/Cooling 
2. Demand
3. Policy
4. Finance

The CMs that are currently available for use are listed below (See [Figure Calculation Modules](#fig-calc-modules)). Their detailed descriptions are provided in the respective sections that can be accessed by clicking on the CM names.

1. District Heating/Cooling

    - District Cooling

2. Demand

    - [Space Cooling Demand](cm-space-cooling-demand.md)
    - [Economic Feasibility](cm-technologies-and-measures/.md)
    - [Comfort Lifestyle and User Behaviour](cm-comfort-lifestyle-and-user-behaviour.md)
    - [Technologies and Measures](cm-technologies-and-measures.md)
    - [Demand-side management/demand-response](cm-demand-side-management-demand-response.md)

3. Policy

    - [Legal and regulatory layers](extra-legal-and-regulatory-aspects.md)

4. Finance

    - [Mapping of the financial instruments](extra-financial-instruments.md)

***Figure Calculation Modules***
<a name="fig-calc-modules></a>
![selection_tool](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure12_calculation_modules.png)



**[Go To Top](#top)**


## How To Cite

Aadit Malla and Ardak Akhatova in CoolLIFE-Wiki, Core Functions.

**[Go To Top](#top)**

## Authors And Reviewers

This page was written by Aadit Malla [EEG-TU WIEN](https://eeg.tuwien.ac.at/) and Ardak Akhatova [e-think](https://www.e-think.ac.at/).

This page was reviewed by Simon Pezzuto [EURAC Research](https://www.eurac.edu/en).

**[Go To Top](#top)**

## License

Copyright © 2024-2025: Aadit Malla, Ardak Akhatova

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

**[Go To Top](#top)**

## Acknowledgement

**[Go To Top](#top)**

We would like to convey our deepest appreciation to the LIFE Programme [CoolLIFE Project](https://www.hotmaps-project.eu/) (Grant Agreement number 101075405), which co-funded the present investigation.

**[Go To Top](#top)**