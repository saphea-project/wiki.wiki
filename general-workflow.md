---
title: "General Workflow"
---


## Introduction

This section provides a general workflow to guide users through the essential steps of using the tool, from selecting regions and enabling data layers to running calculations and viewing results. Whether you're conducting regional energy planning, performing cost-benefit analyses, or exploring cooling demand patterns, this workflow will help streamline your process. 

**[Go To Top](#top)**


## Workflow

Follow these steps to effectively use the SAPHEA Tool:

1. **Define a Territorial Scale**: Begin by selecting the territorial scale that best fits your analysis. Options include:

    - NUTS regions (NUTS0–NUTS3) for broader administrative levels.
    - LAU2 for more localized areas.
    - Hectare-level grids for custom, high-resolution spatial analysis.

The first two options will select working area that corresponds to administrative boundaries, while the hectare level will allow the selection of custom area not bound by administrative regions. 

2. **Select a Region**: Use the [selection tools](core-functions.md#selection-tools) to choose your target region. Draw a custom square, circle, or polygon or upload a GeoJSON file for custom area selection. While with square, circle, or polygon shapes several administrative regions are selected.

3. **Enable the Layers Section**: Go to [Layer](core-functions.md#layers) Tab to visualize the relevant data. Choose from raster layers (e.g., cooling density, climate data). Check out the legend, view metadata, or download datasets for deeper analysis. Go back to the Tools tab and Load Results for viewing the numerical data. On the right side, you will see the Results pane with the information. You can export the indicators in excel file format.

3. **Go to Calculation Modules Tab**: Navigate to the [Calculation Modules](cm-district-heating-potential-areas.md) tab to access the tool's analytical capabilities. Select from available modules and proceed to the detailed instructions on each CM documented in the respective page:

    - [District Heating Potential Areas: User-Defined Thresholds](cm-district-heating-potential-areas.md)
    - [District Heating Potential: Economic Assessment](cm-district-heating-economic-assessment.md)
    - [District Heating Supply](cm-district-heating-supply.md)
    - [Large-Scale Geothermal Heat Pump (LSGEOHP](cm-shallow-geothermal-potential.md)
    - [SAPHEA Geophires](cm-geophires.md)
    - [Shallow Geothermal Potential](cm-large-scale-geothermal-heat-pump.md)

In general, you should insert the 'Session name', define the input parameters (i.e. INPUTS) and input layers, and 'RUN CM'. 

View Results on the map interface and in the Results pane on the right. The results consist of two parts: Indicators and Charts (See [Figure Results - Indicators and Charts](#fig-workflow-results-indicators-charts)). You can further analyze, export, or share the results as needed. 

***Figure Results - Indicators and Charts***
<a name="fig-workflow-results-indicators-charts"></a>
![cm_cooling_demand](https://github.com/coollife-project/wiki/raw/main/assets/cool-life-tool_Figure13_results_indicators_charts.png)


**[Go To Top](#top)**


## How To Cite

Aadit Malla and Ardak Akhatova, in SAPHEA-Wiki, General Workflow

**[Go To Top](#top)**


## Authors And Reviewers

This page was written by Aadit Malla [EEG-TU WIEN](https://eeg.tuwien.ac.at/) and Ardak Akhatova [e-think](https://e-think.ac.at/) 

This page was reviewed by Simon Pezzuto [EURAC Research](https://www.eurac.edu/en)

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

