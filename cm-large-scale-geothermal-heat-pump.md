---
title: "CM: Large-Scale Geothermal Heat Pump (LSGEOHP)"
---

## Introduction

👉 [Click here to access the online tutorial for this module](https://youtu.be/-N0budcybeQ?si=R-f-HI6c94nsMImn)

The integration of large-scale heat pumps in geothermal projects has gained increasing interest over the last years. Here, we provide a brief overview on the working principle of heat pumps and their role in geothermal energy systems. The page explains how heat pumps can be integrated with deep and medium-deep geothermal sources. In addition, it serves as a guide for using the corresponding calculation module (CM-LSGEOHP). 

The CM-LSGEOHP calculation module is designed as an early-stage evaluation tool to estimate the expected thermal output, coefficient of performance (COP), and investment costs of large-scale geothermal heat pumps. The results provide a first rough guidance and must be critically assessed, as they are based on simplified assumptions and are not intended to replace detailed project-specific analyses.

## Working principle of heat pumps

Heat pumps transfer heat from a low-temperature source to a higher-temperature sink by using external energy, normally electricity. The basic components of a compression heat pump* include an evaporator, compressor, condenser, and expansion valve, as shown in the process flow diagram in [Figure - Working Principle Heat Pump](#hp-working-principle). In the evaporator, heat is absorbed from the geothermal brine, causing the refrigerant to evaporate. The vapor is then compressed, which increases both temperature and pressure. In the condenser, the heat is transferred to the heat sink, for example, a district heating network (DHN), before the refrigerant is expanded and the cycle repeats. The simplified T-s diagram illustrates the thermodynamic processes of evaporation, compression, condensation, and expansion. The Sankey diagram in [Figure - Working Principle Heat Pump](#hp-working-principle) further highlights the energy flows, demonstrating that only a relatively small amount of electrical energy is needed to transfer a much larger amount of thermal energy.

***Figure - Working Principle Heat Pump***

<a name="hp-working-principle"></a>

![Working_principle_heat_pump](https://github.com/user-attachments/assets/ef2ff2ef-0445-47d0-bca5-23d84b492239)

The performance of a compression heat pump is characterised by the coefficient of performance (COP), which is the ratio between the useful heat output, thus, the heat supplied to the DHN, and the required input to drive the heat pump, which is the electricity demand of the compressor. Therefore, a COP of e.g. 4 means that by using 1 kWh of electricity, 4 kWh of useful heat at a sufficiently high temperature level can be supplied. Consequently, the higher the COP is, the lower your operational costs (caused by the electricity consumption). However, due to the laws of thermodynamics, the theoretically achievable COP depends on the temperature lift of the heat pump; thus, the difference between the cold temperature source, which is used as an energy source for driving the heat pump and the temperature sink (e.g. the DHN). The higher the temperature lift, the lower the theoretical achievable COP, as shown in [Figure - Heat pump Coefficient of Performance (COP)](#cop-heat-pump). In theory, the so-called Carnot COP represents the theoretical upper limit of the COP; however, in reality, actual heat pumps can achieve a COP of e.g 0.4 to 0.5 of the Carnot COP. 

***Figure - Heat pump Coefficient of Performance (COP)***

<a name="cop-heat-pump"></a>

![COP_Heat_pump](https://github.com/user-attachments/assets/f5cfe954-d238-4d87-97df-d13b92f55e2f)

Next to compression heat pumps, also absorption heat pumps and absorption heat transformers are a promising technological concept. Those absorption systems use heat to drive the system, resulting in a significantly lower power demand. Nevertheless, due to the industry's strong focus on compression heat pumps, this section only addresses those systems.

## Large-scale heat pumps in the context of geothermal projects 

As shown in [Figure - Geothermal Scenarios](#fig-geothermal-scenarios) , large-scale heat pumps can be applied for **two purposes**: 

- Either increasing the thermal capacity of a geothermal heating project 
- or enabling the utilisation of insufficient low geothermal production temperatures. 

**Direct use without heat pump:** In the first scenario, the geothermal brine is produced at a sufficiently high temperature (around 110 °C) to directly supply the district heating network (DHN) at the required temperature (e.g., 105 °C). After transferring heat to the DHN, the cooled brine is reinjected into the reservoir. This setup is highly efficient and straightforward, as it does not require any additional boosting technologies. However, it is only feasible when the geothermal source consistently delivers high production temperatures.

**Capacity increase with the heat pump**: In the second scenario, the geothermal production temperature remains high, but a high-temperature heat pump (HTHP) is added to increase the total heat extraction from the geothermal source. After direct heat transfer to the DHN, the cooled brine, which still contains usable thermal energy, is further cooled by the heat pump. The heat pump upgrades this remaining lower-temperature heat, thus increasing the overall capacity of the system without needing to drill additional wells or increase flow rates.

**Utilization of low production temperatures with the heat pump:** In the third scenario, the geothermal production temperature is too low (e.g., 85–90 °C) to directly supply the DHN at the required temperature. Therefore, a high-temperature heat pump is essential to upgrade the geothermal heat to DHN supply conditions. The heat pump extracts energy from the moderately warm geothermal brine and boosts it to meet the DHN supply temperature requirements. Without the heat pump, the geothermal resource would not be usable for the DHN in this case.

***Figure - Geothermal Scenarios***

<a name="fig-geothermal-scenarios"></a>

![Geothermal scenarios](https://github.com/user-attachments/assets/975d4141-5617-4757-b8d1-55f7adc46cfd)

## Input parameters

**Direct-use calculation module**: 

<a id="table-direct-use"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Geothermal brine mass flow rate</td>
      <td>kg/s</td>
      <td>Mass flow rate of the geothermal brine.</td>
    </tr>
    <tr>
      <td>Geothermal production temperature</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid at the production wellhead.</td>
    </tr>
    <tr>
      <td>Geothermal injection temperature</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid when reinjected into the reservoir. In case of a direct-use without a heat pump, the minimal achievable injection temperature is limited by the DHN return temperature.</td>
    </tr>
    <tr>
      <td>DHN supply temperature</td>
      <td>°C</td>
      <td>Required supply temperature for the district heating network.</td>
    </tr>
    <tr>
      <td>DHN return temperature</td>
      <td>°C</td>
      <td>Return temperature of the district heating network. Mainly determined by the DHN's customer structure.</td>
    </tr>
  </tbody>
</table>

**Capacity increase calculation module**: 
<a id="table-capacity-increase"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Geothermal brine mass flow rate</td>
      <td>kg/s</td>
      <td>Mass flow rate of the geothermal brine.</td>
    </tr>
    <tr>
      <td>Geothermal production temperature</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid at the production wellhead.</td>
    </tr>
    <tr>
      <td>Geothermal injection temperature without a heat pump (optional)</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid when reinjected into the reservoir without installing a heat pump. Used to estimate additional heat extraction potential.</td>
    </tr>
    <tr>
      <td>Minimal feasible geothermal injection temperature</td>
      <td>°C</td>
      <td>Lowest achievable injection temperature considering operational or reservoir constraints.</td>
    </tr>
    <tr>
      <td>DHN supply temperature</td>
      <td>°C</td>
      <td>Required supply temperature for the district heating network.</td>
    </tr>
    <tr>
      <td>DHN return temperature</td>
      <td>°C</td>
      <td>Return temperature of the district heating network. Mainly determined by the DHN's customer structure.</td>
    </tr>
  </tbody>
</table>

**Temperature Increase calculation module**: 
<a id="table-temperature-increase"></a>

<table>
  <thead>
    <tr>
      <th><strong>Input Name</strong></th>
      <th><strong>Unit</strong></th>
      <th><strong>Description</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Geothermal brine mass flow rate</td>
      <td>kg/s</td>
      <td>Mass flow rate of the geothermal brine.</td>
    </tr>
    <tr>
      <td>Geothermal production temperature</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid at the production wellhead.</td>
    </tr>
    <tr>
      <td>Geothermal injection temperature</td>
      <td>°C</td>
      <td>Temperature of the geothermal fluid when reinjected into the reservoir after heat extraction.</td>
    </tr>
    <tr>
      <td>DHN supply temperature</td>
      <td>°C</td>
      <td>Required supply temperature for the district heating network.</td>
    </tr>
    <tr>
      <td>DHN return temperature</td>
      <td>°C</td>
      <td>Return temperature of the district heating network. Mainly determined by the DHN's customer structure.</td>
    </tr>
  </tbody>
</table>

## Sample Run

The LSGEOHP tool can be used in two ways: Either by using it directly on the SAPHEA page (similar to Geophires, etc.) or as a stand-alone HTML file, which can be directly executed in your browser. 

**Access the tool in the SAPHEA decision support toolbox**: [Click here](https://saphea.hevs.ch/map)

**Access the tool in your browser**: [Click here](https://rawcdn.githack.com/saphea-project/wiki/425bc16b684a42e8d923cec4d1182a78489fedf5/assets/Saphea_LSGEOHP-tool.html)


In [Figure - Landing Page](#fig-landing-page) you see how to access the CM within the SAPHEA decision support tool by selecting "Calculation modules" and then "CM-LSGEOHP" and the landing page of the stand-alone calculation tool. 

***Figure - Landing page of the stand-alone calculation tool***

<a name="fig-landing-page"></a>

![LSGEOHP_Tool_landing_page](https://github.com/user-attachments/assets/f35e966e-d66e-48f9-bfc5-92af4db0345f)

For better clarity, the following steps are explained using the stand-alone calculation tool. Once the desired calculation module is selected, the necessary input fields appear ([Figure - Input](#fig-cm-large-input)). 

***Figure CM Large-scale HP - Input***

<a name="fig-cm-large-input"></a>

![Example supply input](https://github.com/user-attachments/assets/cc37b21d-8768-40d6-ab91-2a0807444f88)

Once all necessary data are filled in with plausible values (otherwise red warnings will appear), the calculation button gets enabled and the user can start the calculation. The results will be displayed in a short section at the end of the page, summarizing the key results, such as heat output from the large-scale heat pump, its COP or the necessary investment costs (see [Figure - Results](#fig-cm-large-results)). 

***Figure CM Large-scale HP - Results***

<a name="fig-cm-large-results"></a>

![Results_section_example](https://github.com/user-attachments/assets/597432af-e68f-47c7-89c5-affe9a54abab)


## How To Cite

Ludwig Irrgang, Amedeo Ceruti, Christopher Schifflechner, Ali Kök in SAPHEA-Wiki, CM Large-scale geothermal heat pump.

## Authors And Reviewers
This page is written by Ludwig Irrgang, Amedeo Ceruti and Christopher Schifflechner [Technical University of Munich](https://www.epe.ed.tum.de/es/startseite/).

This page is reviewed by Ali Kök [EEG-TU Wien](https://eeg.tuwien.ac.at/).

In case of any questions, please reach out to Ludwig Irrgang: ludwig.irrgang(at)tum.de 
## License

Creative Commons Attribution 4.0 International License

This work is licensed under a Creative Commons CC BY 4.0 International License.

SPDX-License-Identifier: CC-BY-4.0

License-Text: https://spdx.org/licenses/CC-BY-4.0.html

## References and further literature
* Background information on various scenarios regarding the integration of geothermal energy into district heating networks: [Zosseder et al. (2024): SAPHEA Scenario Catalogue](https://www.cee.ed.tum.de/fileadmin/w00cbe/hydro/Pictures/pic_projects/SAPHEA/SAPHEA_Scenario_Catalogue.pdf)
* Background information regarding high-temperature heat pumps: [Arpagaus et al. (2018): High temperature heat pumps: Market overview, state of the art, research status, refrigerants, and application potentials](https://doi.org/10.1016/j.energy.2018.03.166) 
* Background information regarding performance and cost functions of large-scale compression heat pumps: [Jesper et al. (2021): Large-scale heat pumps: Uptake and performance modelling of market-available devices](https://doi.org/10.1016/j.energy.2018.03.166) 
* Background information regarding large-scale compression heat pumps to maximize the capacity of geothermal projects: [Jeßberger et al. (2024): Maximising the potential of deep geothermal energy: Thermal output increase by large-scale heat pumps](https://doi.org/10.1016/j.applthermaleng.2024.124240) 
* Background information regarding large-scale compression heat pumps to utilize medium-deep geothermal sources with insufficient temperatures: [Jeßberger et al. (2025): Medium-deep geothermal resources in the Molasse Basin: A geological, techno-economic, and ecological study of large-scale heat pump integration](https://doi.org/10.1016/j.renene.2025.123147) 
* Background information regarding absorption heat pumps in the context of geothermal applications: [Irrgang et al. (2023): Absorptionstechnologien im
 Überblick (in German)](https://www.researchgate.net/publication/376650564_Kalteerzeugung_aus_Tiefengeothermie_-_Absorptionstechnologien_im_Uberblick) 

## Acknowledgement

We want to convey our deepest appreciation to the HORIZON Europe Actions [SAPHEA Project](https://www.saphea.eu/) (Grant Agreement number 101075510), which co-funded the present investigation.

**[Go To Top](#top)**
