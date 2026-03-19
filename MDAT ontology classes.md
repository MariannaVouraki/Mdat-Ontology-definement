# MDAT Ontology – Classes

This document provides a human-readable definition of the **MDAT ontology classes** that were developed specifically within the context of the **MDAT Pilot scenarios (UPCAST project)**.


Only **domain-specific concepts introduced in the pilot scenarios** are included.

---

# Scenario 1 – Urban Green Indicators

## mdat:UrbanTree
Represents an urban tree as a data unit within the dataset.

## mdat:TreeCategory
Represents the classification or grouping of urban trees by species.

## mdat:PopulationCount
Represents the total permanent population of the Municipality used in indicator calculations.

## mdat:ExtractSubset
Represents a processing operation that selects a subset of records or rows from a dataset.

## mdat:SelectColumns
Represents a processing operation that selects specific attributes or columns from a dataset.

## mdat:CalculateIndicator
Represents a processing operation that derives new data through mathematical or statistical computation.

---

# Scenario 2 – Air Quality & Population Exposure

## mdat:AirPollutant
Represents a measurable atmospheric pollutant (e.g., SO₂, NO₂, PM₂.₅).

## mdat:MonitoringStation
Represents a physical location where air-quality measurements are collected.

## mdat:EnvironmentalData
Represents a dataset containing environmental measurements (non-personal data).

## mdat:DemographicData
Represents a dataset containing aggregated population or demographic information.

## mdat:ExtendedPopulationData
Represents a higher-resolution demographic dataset provided under negotiated or controlled access.

## mdat:ExposureIndicator
Represents pollutant exposure per inhabitant (per-capita environmental burden).

## mdat:AirPollutionIndex
Represents a composite indicator summarizing pollution exposure.

## mdat:DerivedIndicator
Represents a derived analytical metric produced from data processing.

## mdat:NegotiatedAccessPolicy
Represents a policy defining graded or negotiated access conditions between data provider and researcher.

## mdat:CalculateMeanPollutant
Represents the operation of calculating average pollutant values.

## mdat:StationDistrictMapping
Represents the operation of mapping monitoring stations to administrative districts.

## mdat:PollutantLimitCheck
Represents the operation of evaluating pollutant measurements against regulatory thresholds.

## mdat:PollutantMean
Represents the average pollutant concentration over a defined period.

## mdat:PollutantLimit
Represents an official reference threshold for pollutant concentration.

---

# Scenario 3 – Energy Consumption & CO₂ Emissions

## mdat:EnergyDataset
Represents a dataset containing energy consumption values (e.g., kWh per category and year).

## mdat:CO2EmissionDataset
Represents a dataset containing computed CO₂ emission values derived from energy consumption data.

## mdat:EnergyEmissionVisualisation
Represents visual outputs (e.g., charts, graphs) related to energy consumption and CO₂ emissions.

## mdat:ComputeCO2Emissions
Represents the operation of calculating CO₂ emissions from energy data.

## mdat:GenerateEmissionVisuals
Represents the operation of generating charts and visual outputs for emissions analysis.

---

# Notes

- These classes were introduced **only where existing vocabularies (DPV, ODRL)** were not sufficient.
- The MDAT ontology acts as a **domain-specific extension layer** for the pilot scenarios.
- Each class corresponds directly to concepts used in the analytical workflows of the Thessaloniki Data Space.

---