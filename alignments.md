# MDAT Ontology – Alignments with DPV and ODRL

## Overview

The **MDAT Ontology** is designed as a **domain-specific extension layer** that complements existing standard vocabularies, primarily:

- **DPV 2.2 (Data Privacy Vocabulary)**
- **ODRL 2.2 (Open Digital Rights Language)**

The ontology does not aim to replace these standards, but to extend them by introducing **scenario-specific semantic concepts** required for the MDAT pilot within the UPCAST project.

---

## Alignment Strategy

The semantic modeling approach follows a clear separation of concerns:

| Layer | Vocabulary | Role |
|------|-----------|------|
| Governance & Processing | DPV | Describes data categories, processing operations, and roles |
| Usage & Permissions | ODRL | Describes actions such as use, derive, display, distribute |
| Domain Semantics | MDAT | Defines scenario-specific concepts and analytical terms |

---

## DPV Alignment

DPV is used to model:

- data types (e.g. demographic, environmental)
- processing operations (e.g. collect, transform, derive)
- roles (data controller, processor, recipient)
- governance concepts (restricted data, access control)

### Example Mapping

| Concept | DPV Term | Notes |
|--------|----------|------|
| Population Dataset | dpv:DemographicData | Non-personal aggregated data |
| Environmental Dataset | dpv:EnvironmentalData | Pollution measurements |
| Derived Dataset | dpv:DerivedData | Output of analytical workflows |
| Data Analyst | dpv:DataProcessor | Performs transformations |
| Researcher | dpv:DataUser / dpv:Recipient | Uses results |

---

## ODRL Alignment

ODRL is used to model:

- actions performed on data
- permissions and usage semantics
- sharing and reproduction of outputs

### Example Mapping

| Action | ODRL Term | Notes |
|-------|----------|------|
| Load / Use dataset | odrl:use | Access and read data |
| Transform dataset | odrl:use / odrl:derive | Processing operations |
| Derive indicators | odrl:derive | Creation of new data |
| Display graphs | odrl:display | Visualisation |
| Share results | odrl:distribute | Dissemination |

---

## MDAT Extension Layer

The MDAT ontology introduces **domain-specific concepts** where DPV and ODRL are too generic.

### Key Extension Areas

#### 1. Domain Data Concepts
- `mdat:UrbanTree`
- `mdat:TreeCategory`
- `mdat:AirPollutant`
- `mdat:MonitoringStation`
- `mdat:EnergyDataset`

#### 2. Analytical Indicators
- `mdat:ExposureIndicator`
- `mdat:AirPollutionIndex`
- `mdat:DerivedIndicator`
- `mdat:PollutantMean`
- `mdat:PollutantLimit`

#### 3. Processing Operations
- `mdat:ExtractSubset`
- `mdat:SelectColumns`
- `mdat:CalculateIndicator`
- `mdat:CalculateMeanPollutant`
- `mdat:ComputeCO2Emissions`

#### 4. Governance Extensions
- `mdat:ExtendedPopulationData`
- `mdat:NegotiatedAccessPolicy`

---

## Example Integration

A typical workflow step can be described as:

- **DPV** → defines the processing type (e.g. `dpv:Derive`)
- **ODRL** → defines the action (e.g. `odrl:derive`)
- **MDAT** → defines the domain-specific operation (e.g. `mdat:CalculateIndicator`)

This layered approach ensures:

- semantic clarity  
- interoperability  
- extensibility  
- compliance with existing standards  

---

## Design Principle

The MDAT ontology follows this principle:

> **Reuse existing vocabularies whenever possible. Extend only when necessary.**

Custom MDAT terms are introduced **only where domain-specific precision is required**, ensuring minimal overlap with existing standards.

---

## Summary

The MDAT Ontology:

- builds on **DPV** for processing and data semantics  
- builds on **ODRL** for usage and permissions  
- extends both with **domain-specific analytical concepts**  

This approach enables the consistent semantic representation of **data-driven workflows in Thessaloniki Data Space scenarios** while maintaining alignment with widely adopted standards.

---