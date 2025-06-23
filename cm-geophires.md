---
title: "CM: SAPHEA Geophires"
---

## Introduction 

👉 [Click here to access the online tutorial for this module](https://www.youtube.com/watch?v=44Igq02Eoos&list=PLhwt57nEFA8kEU364AB35fA1kI-u9gd_l&index=3&ab_channel=e-thinkenergyresearch)


The SAPHEA GEOPHIRES Calculation Module (CM) is an integral part of the SAPHEA decision support toolbox, developed to support the planning and evaluation of geothermal district heating and cooling (geoHC) networks across Europe. It incorporates the GEOPHIRES (GEOthermal energy for Production of Heat and electricity Economically Simulated) techno-economic simulation model into the SAPHEA platform, enabling comprehensive assessments of geothermal energy systems.

Originally developed as a standalone simulation tool, GEOPHIRES estimates key project parameters such as capital and operational costs, energy production, and the levelized cost of energy (LCOE). Within the SAPHEA toolbox, it has been enhanced and tailored to:

- Simulate the **direct use of hydro-geothermal** resources for district heating applications
- Seamlessly integrate with the Hotmaps platform, allowing users to populate input parameters via a user-friendly interface
- Generate results in various formats—indicators, diagrams, and GIS layers—to support informed decision-making
- Enable scenario analysis, allowing users to modify input parameters and explore alternative geoHC development strategies

This module is designed to make geothermal project assessment more accessible, transparent, and adaptable to different regional contexts.

**[Go To Top](#top)**

## Input

This section describes the inputs, including basic and advanced input parameters of the CM. 

### Inputs

<a id="table-inputs"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Default Value</strong></th>
      <th><strong>Min Value</strong></th>
      <th><strong>Max Value</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Reservoir Depth</td>
      <td>km</td>
      <td>3</td>
      <td>1.5</td>
      <td>5.0</td>
      <td>Depth of the reservoir.</td>
    </tr>
    <tr>
      <td>Gradient</td>
      <td>degC/km</td>
      <td>30</td>
      <td>0.0</td>
      <td>500.0</td>
      <td>Temperature gradient with depth in the hydrothermal reservoir.</td>
    </tr>
    <tr>
      <td>Number of Production Wells</td>
      <td></td>
      <td>1</td>
      <td>1.0</td>
      <td>20.0</td>
      <td>Number of (identical) production wells.</td>
    </tr>
    <tr>
      <td>Number of Injection Wells</td>
      <td></td>
      <td>1</td>
      <td>1.0</td>
      <td>20.0</td>
      <td>Number of (identical) injection wells.</td>
    </tr>
    <tr>
      <td>Production Flow Rate per Well</td>
      <td>kg/s</td>
      <td>50</td>
      <td>1.0</td>
      <td>500.0</td>
      <td>Geofluid flow rate per production well.</td>
    </tr>
    <tr>
      <td>Injection Temperature</td>
      <td>degC</td>
      <td>40</td>
      <td>0.0</td>
      <td>200.0</td>
      <td>Constant geofluid injection temperature at injection wellhead.</td>
    </tr>
  </tbody>
</table>



### Basic Inputs

<a id="table-basic-inputs"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Default Value</strong></th>
      <th><strong>Min Value</strong></th>
      <th><strong>Max Value</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Productivity Index</td>
      <td>kg/s/bar</td>
      <td>10</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Ratio of production well flow rate over inflow pressure drop.</td>
    </tr>
    <tr>
      <td>Injectivity Index</td>
      <td>kg/s/bar</td>
      <td>10</td>
      <td>0.01</td>
      <td>1000.0</td>
      <td>Ratio of injection well flow rate over outflow pressure drop.</td>
    </tr>
    <tr>
      <td>Surface Temperature</td>
      <td>degC</td>
      <td>10</td>
      <td>-50.0</td>
      <td>50.0</td>
      <td>Surface temperature used for calculating bottom-hole temperature.</td>
    </tr>
    <tr>
      <td>End-Use Efficiency Factor</td>
      <td></td>
      <td>0.9</td>
      <td>0.1</td>
      <td>1.0</td>
      <td>Constant thermal efficiency of the direct-use application.</td>
    </tr>
    <tr>
      <td>Utilization Factor</td>
      <td></td>
      <td>0.6</td>
      <td>0.1</td>
      <td>1.0</td>
      <td>Ratio of the time the plant is running in normal production in a year.</td>
    </tr>
    <tr>
      <td>Plant Lifetime</td>
      <td>years</td>
      <td>30</td>
      <td>1.0</td>
      <td>100.0</td>
      <td>Lifetime of the geothermal plant.</td>
    </tr>
    <tr>
      <td>EUR to USD Exchange Rate</td>
      <td></td>
      <td>1.09</td>
      <td>0.1</td>
      <td>10.0</td>
      <td>Conversion rate from EUR to USD.</td>
    </tr>
    <tr>
      <td>Discount Rate</td>
      <td></td>
      <td>0.04</td>
      <td>0.0</td>
      <td>1.0</td>
      <td>Discount rate used for LCOH calculation.</td>
    </tr>
  </tbody>
</table>



### Advanced Inputs

<a id="table-advanced-inputs"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Default Value</strong></th>
      <th><strong>Min Value</strong></th>
      <th><strong>Max Value</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Reservoir Stimulation CapEx Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for reservoir stimulation capital cost correlation.</td>
    </tr>
    <tr>
      <td>Surface Plant CapEx Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for surface plant capital cost correlation.</td>
    </tr>
    <tr>
      <td>Field Gathering System CapEx Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for field gathering system capital cost correlation.</td>
    </tr>
    <tr>
      <td>Exploration CapEx Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for exploration capital cost correlation.</td>
    </tr>
    <tr>
      <td>Wellfield O&M Cost Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for wellfield operation &amp; maintenance cost correlation.</td>
    </tr>
    <tr>
      <td>Surface Plant O&M Cost Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for surface plant operation &amp; maintenance cost correlation.</td>
    </tr>
    <tr>
      <td>Water Cost Adjustment Factor</td>
      <td></td>
      <td>1</td>
      <td>0.0</td>
      <td>10.0</td>
      <td>Multiplier for make-up water cost correlation.</td>
    </tr>
    <tr>
      <td>Electricity Rate</td>
      <td>EUR/kWh</td>
      <td>0.1</td>
      <td>0.01</td>
      <td>10.0</td>
      <td>Price of electricity to calculate pumping costs.</td>
    </tr>
  </tbody>
</table>


**[Go To Top](#top)**

## Output
Upon completion of a simulation, the SAPHEA GEOPHIRES module generates a comprehensive set of outputs that provide insights into the technical and economic performance of the geothermal system. These outputs are accessible through the SAPHEA platform and are also available for download in various formats.

### Platform Indicators
Within the SAPHEA platform, key performance indicators (KPIs) are presented to offer a quick overview of the simulation results:

<a id="table-outputs"></a>

<table>
  <thead>
    <tr>
      <th><strong>Indicator</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>LCOH</td>
      <td>EUR/MWh_th</td>
      <td>Levelized Cost of Heat, representing the average cost per megawatt-hour of thermal energy produced over the system's lifetime.</td>
    </tr>
    <tr>
      <td>Drilling and Completion Costs</td>
      <td>MEUR</td>
      <td>Total capital expenditure associated with drilling and completing all production and injection wells.</td>
    </tr>
    <tr>
      <td>Drilling and Completion Costs per Well</td>
      <td>MEUR</td>
      <td>Average cost for drilling and completing a single well, providing insight into individual well investments.</td>
    </tr>
    <tr>
      <td>Stimulation Costs</td>
      <td>MEUR</td>
      <td>Costs related to enhancing the permeability of the reservoir, typically through hydraulic stimulation techniques.</td>
    </tr>
    <tr>
      <td>Surface Power Plant Costs</td>
      <td>MEUR</td>
      <td>Capital costs for constructing the surface facilities required for energy conversion and distribution.</td>
    </tr>
    <tr>
      <td>Field Gathering System Costs</td>
      <td>MEUR</td>
      <td>Expenses associated with the network of pipelines and equipment that transport geothermal fluids between wells and the surface plant.</td>
    </tr>
    <tr>
      <td>Total Surface Equipment Costs</td>
      <td>MEUR</td>
      <td>Aggregate costs encompassing all surface installations, including the power plant and gathering systems.</td>
    </tr>
    <tr>
      <td>Exploration Costs</td>
      <td>MEUR</td>
      <td>Investments made in geological surveys, drilling exploratory wells, and other activities to assess the geothermal resource.</td>
    </tr>
    <tr>
      <td>Total Capital Costs</td>
      <td>MEUR</td>
      <td>The sum of all upfront investments required to develop the geothermal project, combining drilling, stimulation, surface equipment, and exploration costs.</td>
    </tr>
    <tr>
      <td>Wellfield O&M Costs</td>
      <td>MEUR/yr</td>
      <td>Annual operation and maintenance expenses for the wellfield, including routine inspections, repairs, and monitoring.</td>
    </tr>
    <tr>
      <td>Surface Plant O&M Costs</td>
      <td>MEUR/yr</td>
      <td>Yearly costs for operating and maintaining the surface power plant facilities.</td>
    </tr>
    <tr>
      <td>Make-Up Water O&M Costs</td>
      <td>MEUR/yr</td>
      <td>Operational costs associated with sourcing and managing additional water required to compensate for losses in the system.</td>
    </tr>
    <tr>
      <td>Average Annual Pumping Costs</td>
      <td>MEUR/yr</td>
      <td>Yearly expenses for the energy consumed by pumps to circulate geothermal fluids through the system.</td>
    </tr>
    <tr>
      <td>Total Operating and Maintenance Costs</td>
      <td>MEUR/yr</td>
      <td>Combined annual O&M costs, providing a comprehensive view of the recurring expenses of the geothermal operation.</td>
    </tr>
    <tr>
      <td>Bottom-Hole Temperature</td>
      <td>°C</td>
      <td>The temperature at the bottom of the production wells, indicating the quality of the thermal resource.</td>
    </tr>
    <tr>
      <td>Average Production Well Temperature Drop</td>
      <td>°C</td>
      <td>The average decrease in temperature of the geothermal fluid as it travels from the reservoir to the surface, affecting energy conversion efficiency.</td>
    </tr>
    <tr>
      <td>Average Pumping Power</td>
      <td>MW_e</td>
      <td>Mean electrical power required to operate the pumps, reflecting the energy input needed for fluid circulation.</td>
    </tr>
    <tr>
      <td>Plant Outlet Pressure</td>
      <td>kPa</td>
      <td>The pressure of the geothermal fluid as it exits the surface plant, relevant for system design and safety considerations.</td>
    </tr>
    <tr>
      <td>Production Wellhead Pressure</td>
      <td>kPa</td>
      <td>Pressure measured at the top of the production wells, important for monitoring well performance.</td>
    </tr>
    <tr>
      <td>Average Injection Well Pump Pressure Drop</td>
      <td>kPa</td>
      <td>Average pressure loss encountered by the fluid as it is injected back into the reservoir, influencing pump sizing and energy requirements.</td>
    </tr>
    <tr>
      <td>Average Production Well Pump Pressure Drop</td>
      <td>kPa</td>
      <td>Average pressure decrease experienced by the fluid as it is lifted from the reservoir to the surface, affecting pump performance and energy consumption.</td>
    </tr>
  </tbody>
</table>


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

## Sample Run

### Step 1: Select the region
The current version of the SAPHEA GEOPHIRES CM does not retrieve data based on the selected region and solely works with the user-provided or default data. Therefore, the user can choose any region. In the upcoming production release, the surface temperatures will be retrieved from the respective layer based on the chosen region.

Please note that CMs will be deactivated and displayed in red if no region is selected.

***Figure CM - SAPHEA GEOPHIRES: Selection of the working region (LAU2)***

<a name="fig-cm_geophires_lau_2"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_lau_2.png">

### Step 2: Enter the input parameters
After selecting the region, users should click on the "Calculation Modules" tab located in the left pane. Next, click on "CM - SAPHEA GEOPHIRES" to display the input options.

The inputs are organized into several levels, ranging from the most basic to the most advanced. The first level of input parameters is referred to as "INPUTS," which consists of the fundamental input parameters. The full list of parameters in this category, along with their default, maximum, and minimum values and descriptions, can be found in [Table: Inputs](#table-inputs).

***Figure CM - SAPHEA GEOPHIRES: Selection of the input parameters***

<a name="fig-cm_geophires_input"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_input.png">

### Step 3: Enter the basic input parameters

After scrolling down in the inputs section, users will find the "Basic Inputs" category. This section includes a combination of expert-level parameters, such as productivity and injectivity indexes, as well as operational parameters like end-use efficiency and lifetime. The full list of parameters in this category, along with their default, maximum, and minimum values and descriptions, can be found in [Table: Basic Inputs](#table-basic-inputs).

***Figure CM - SAPHEA GEOPHIRES: Selection of the basic input parameters***

<a name="fig-cm_geophires_basic_input"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_basic_input.png">

### Step 4: Enter the advanced input parameters

After further scrolling down in the inputs section, the user will find the "ADVANCED INPUTS: (LEVEL 1)" category. This section includes primarily cost adjustment factors. These parameters allow users to scale specific cost components — such as drilling, surface plant installation, or operation and maintenance — based on their own estimates or real-world cost data. By adjusting these factors, users can align the model's default cost function with their own cost structure, improving the accuracy and relevance of the results. The full list of parameters in this category, along with their default, maximum, and minimum values and descriptions, can be found in [Table: Advanced Inputs](#table-advanced-inputs).

***Figure CM - SAPHEA GEOPHIRES: Selection of the advanced input parameters***

<a name="fig-cm_geophires_advanced_input"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_advanced_input.png">

### Step 5: Run the CM and retrieve the results
Users can start the calculation by scrolling down to the bottom of the inputs section and clicking on the "RUN CM" button. The calculation should take only a few seconds. Then, a results tab will appear on the right-hand side of the screen. In this tab, the main indicators are displayed to offer a quick overview of the simulation results. The full list of indicators, alongside their units and descriptions, is available in [Table: Platform Indicators](#table-outputs).

***Figure CM - SAPHEA GEOPHIRES: Indicators displayed on the platform***

<a name="fig-cm_geophires_indicators"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_indicators.png">

The users also have the option to export results. The buttons to export results are located at the bottom of the results section.
There are two methods available for exporting the results:

1. Exporting indicators
   - By clicking the "EXPORT INDICATORS" button, users can export a CSV file consisting of the indicators displayed in the results section.
2. Exporting detailed results
   - By clicking the "EXPORT EXTRA FILES" button, users can download a ZIP file that contains four output files: two in XLSX format and two in TXT format. Both the XLSX and TXT files contain the same data. The TXT files are convenient for displaying results in a single tab, while the XLSX files are organized into multiple tabs, making it easy to copy and paste data for further analysis.

***Figure CM - SAPHEA GEOPHIRES: Exporting results***

<a name="fig-cm_geophires_export_indicators"></a> 

<img src="https://github.com/saphea-project/wiki/raw/main/assets/fig-cm_geophires_export_indicators.png">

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
