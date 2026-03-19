# MDAT Ontology Definition

## Overview

The **MDAT Ontology** is a custom domain ontology developed by the **Metropolitan Development Agency of Thessaloniki S.A. – Development Organization of Local Government (MDAT)** within the framework of the **UPCAST project**.

The ontology was designed to semantically support the **pilot scenarios implemented using datasets from the Thessaloniki Data Space (TDS)**. Its primary purpose is to provide a structured and formal definition of **data terms**, datasets, processing operations, roles, and derived indicators used throughout the analytical workflows of the pilot.

While existing standard vocabularies such as **DPV 2.2 (Data Privacy Vocabulary)** and **ODRL 2.2 (Open Digital Rights Language)** are used for modeling data governance, processing, and access control, they were not sufficient to fully capture the **domain-specific semantics** required by the MDAT pilot scenarios. Therefore, the MDAT ontology introduces a dedicated namespace (`mdat:`) to define additional concepts tailored to the needs of the project.

---

## Context of Development

The MDAT Ontology was developed:

- by **MDAT** & **OKFN**
- within the **UPCAST project**
- to support **data-driven pilot scenarios** of the **Thessaloniki Data Space**
- and to enable a **clear and formal definition of domain-specific data terms**

The ontology provides a **shared semantic framework** that ensures:

- consistency across datasets and workflows  
- interoperability between systems and actors  
- reusability of analytical components  
- clarity in the definition of processing steps and outputs  

It directly supports pilot scenarios related to:

- Urban Green Indicators  
- Air Quality and Population Exposure  
- Energy Consumption and CO₂ Emissions  

---

## Purpose of the Ontology

The MDAT Ontology acts as a **domain extension layer** that complements standard vocabularies by introducing concepts specific to the analytical and operational needs of the MDAT pilot.

It enables:

- semantic description of datasets used in scenarios  
- formalization of data processing operations  
- definition of derived datasets and indicators  
- representation of workflow steps and analytical logic  
- integration of domain knowledge with governance models  

---

## MDAT Namespace and Custom Terms

To address domain-specific requirements, the ontology introduces concepts under the **`mdat:` namespace**. These terms specialize and extend existing semantic models to accurately represent the datasets, operations, and analytical outputs used in the scenarios.

---

## Domain-Specific Concepts

### Urban Green Scenario Concepts

- **mdat:UrbanTree**  
  Represents an urban tree as a data unit.

- **mdat:TreeCategory**  
  Represents classification or grouping of trees by species.

- **mdat:PopulationCount**  
  Represents the total permanent population used for indicator calculations.

---

### Processing Operation Concepts

- **mdat:ExtractSubset**  
  Represents the operation of selecting a subset of records from a dataset.

- **mdat:SelectColumns**  
  Represents the operation of selecting specific attributes or columns.

- **mdat:CalculateIndicator**  
  Represents the derivation of new indicators through computation.

---

### Air Quality & Population Exposure Concepts

- **mdat:AirPollutant**  
  Represents a measurable atmospheric pollutant.

- **mdat:MonitoringStation**  
  Represents a physical station collecting environmental measurements.

- **mdat:EnvironmentalData**  
  Represents datasets containing environmental measurements.

- **mdat:DemographicData**  
  Represents datasets containing population or demographic data.

- **mdat:ExtendedPopulationData**  
  Represents high-resolution demographic data provided under controlled access.

- **mdat:ExposureIndicator**  
  Represents pollutant exposure per capita.

- **mdat:AirPollutionIndex**  
  Represents a composite pollution indicator.

- **mdat:DerivedIndicator**  
  Represents a derived analytical metric.

- **mdat:NegotiatedAccessPolicy**  
  Represents a policy governing negotiated or graded dataset access.

- **mdat:CalculateMeanPollutant**  
  Represents the calculation of average pollutant values.

- **mdat:StationDistrictMapping**  
  Represents mapping between monitoring stations and administrative districts.

- **mdat:PollutantLimitCheck**  
  Represents evaluation against regulatory pollution limits.

---

### Energy & CO₂ Emissions Concepts

- **mdat:EnergyDataset**  
  Represents datasets of energy consumption.

- **mdat:CO2EmissionDataset**  
  Represents datasets of computed CO₂ emissions.

- **mdat:EnergyEmissionVisualisation**  
  Represents visual outputs related to energy and emissions.

- **mdat:ComputeCO2Emissions**  
  Represents the calculation of CO₂ emissions from energy data.

- **mdat:GenerateEmissionVisuals**  
  Represents the generation of charts and visual analytics outputs.

---

## Summary

The **MDAT Ontology** is a **purpose-built semantic model** developed to support the analytical workflows of the MDAT pilot within the UPCAST project.

It provides a structured way to define:

- datasets and their characteristics  
- processing operations and workflows  
- roles and actors  
- access policies and governance elements  
- derived indicators and analytical outputs  

By combining standard vocabularies (**DPV, ODRL**) with **custom domain-specific extensions**, the ontology ensures that the pilot scenarios are:

- semantically consistent  
- interoperable  
- extensible  
- aligned with policy-aware data processing principles  

---

## Credits and Acknowledgements

The MDAT Ontology was developed as part of the MDAT Pilot within the UPCAST project.

**Main Author**
- Marianna Vouraki @MDAT

**Contributors**
- Notis Filippidis  @OKFN
- Elisavet Parisi  @OKFN

---