# Spring Hill Public Engagement Materials

## Overview

This repository contains the data processing, analysis, mapping inputs, and document generation workflows used to produce public engagement materials for Spring Hill, Tennessee. The materials include demographic, housing, employment, affordability, and land use analyses for Spring Hill and its surrounding counties, Maury and Williamson.

## Getting Started

Clone the repository and open the repository root in Visual Studio Code. Select the appropriate Python environment and Jupyter notebook kernel. If an `environment.yml` is included, create the environment using `conda env create -f environment.yml`.

Confirm access to the shared network drive, Census SQLite database, and external data referenced in the notebooks. Review file paths before running the notebooks, particularly if the repository has been cloned to a different location.

## Notebook Execution Order

Notebooks are not entirely independent. Several generate intermediate datasets that are consumed by subsequent notebooks. When refreshing the entire project, use the following sequence.

| Step | Notebook(s) | Purpose and dependencies |
| --- | --- | --- |
| 1 | ACS | Processes American Community Survey data for downstream analyses. Run first. |
| 1 | Zillow | Processes housing market data for downstream analyses. Run first. |
| 2 | Salary to Afford Calculator | Calculates housing affordability metrics. Run after Zillow and ACS, but before the ATAGLANCE notebooks. |
| 2 | Degrees of Vulnerability | Generates data for GIS mapping. Run after ACS. |
| 2 | Employment by Block | Generates block-level employment data for GIS mapping. |
| 2 | Population and Housing Units by Block | Generates block-level population and housing unit data for GIS mapping. |
| 2 | Land Use by Parcel and County | Generates land use data for GIS mapping and At a Glance posters. Run before the relevant ATAGLANCE notebooks. |
| Optional | Woods and Poole | Examines county-level population estimates. This is an exploratory notebook rather than a required production step. |
| 3 | ATAGLANCE topical notebooks | Prepare topic-specific statistics and materials for the At a Glance posters. Run after upstream data processing and the Salary to Afford Calculator. |
| 4 | DOCOUTPUT | Generates document outputs using the materials prepared by the topical ATAGLANCE notebooks. Run last in the poster production workflow. |
| Independent | Municipality Summary | Generates its own output directly and does not require DOCOUTPUT. Review its input paths before running. |

Notebook names above are descriptive labels; refer to the repository for exact filenames. Notebooks within the same step may be run independently once their required inputs are available.

## Data Availability and Outstanding Inputs

Most materials required to reproduce the analyses are already available. The following inputs require additional attention:

| Notebook | Outstanding input |
| --- | --- |
| `ATAGLANCE_LANDUSE` | GIS-derived surface data referenced by the notebook. Coordinate with the GIS team to obtain or refresh these inputs. |
| `ATAGLANCE_POPULATION` | Interim-year Spring Hill population estimates from UrbanSIM. Obtain the appropriate estimates and confirm the years and input paths. |

Top employer information can be obtained from the [Tennessee Department of Economic and Community Development (TNECD) County Profiles](https://tnecd.com/county-profiles/). Refer to the Maury and Williamson County profiles as appropriate and update source dates when refreshing employer information.

## Updating ACS Data

The existing workflow uses the 2020–2024 ACS five-year estimates. When the 2021–2025 ACS five-year estimates become available in the Census SQLite database, update the relevant database table references, input paths, and citations in the following notebooks:

- [ ] `ACS`
- [ ] `Degrees of Vulnerability`
- [ ] `Salary to Afford Calculator`
- [ ] `ATAGLANCE_HOUSING`
- [ ] `ATAGLANCE_HOUSING_SH`
- [ ] `ATAGLANCE_POPULATION`

Confirm that the new table is populated and that its schema and geographic coverage are compatible with the existing workflow. Update ACS vintage references in chart labels, source notes, tables, and generated documents where applicable. Rerun the upstream notebooks and regenerate downstream deliverables so that outputs do not inadvertently mix ACS vintages.

Do not change historical ACS or Decennial Census references that are intentionally retained as comparison years.

## Methodological Note: Spring Hill Housing Unit Change

`ATAGLANCE_HOUSING_SH` includes a housing unit change metric that compares Decennial Census data with an ACS five-year estimate.

The Census Bureau's Population Estimates Program (PEP) does not produce housing unit estimates at the subcounty level, so the ACS was used as the closest available alternative for Spring Hill. The source difference is explicitly cited in the existing materials.

The Decennial Census is a point-in-time count, whereas the ACS five-year estimate represents a period estimate and is subject to sampling uncertainty. The resulting change metric should therefore not be interpreted as a comparison between two equivalent point-in-time counts. Future maintainers should review whether to retain this metric, revise its presentation, or use another suitable source if one becomes available. Preserve clear source documentation in any revised output.

## GIS Team Deliverables

The following notebooks prepare data intended for mapping by the GIS team:

- Degrees of Vulnerability
- Employment by Block
- Population and Housing Units by Block
- Land Use by Parcel and County

Land Use by Parcel and County serves both the mapping and At a Glance workflows. Coordinate any updates to shared land use inputs so the maps and posters remain consistent.

## Final Deliverables

Completed deliverables are located at:

```text
G:\3-GitHub\Spring-Hill-Public-Engagement-Materials\4-deliverables
```

The topical ATAGLANCE notebooks prepare poster materials, and DOCOUTPUT assembles the associated document outputs. Municipality Summary generates its output independently. GIS mapping inputs are prepared through the notebooks identified above.

## Refresh and Quality Control Checklist

- [ ] Confirm access to the repository, database, network paths, and Python environment.
- [ ] Verify source vintages and update data and citations where appropriate.
- [ ] Obtain outstanding GIS surface data and UrbanSIM interim-year population estimates.
- [ ] Run ACS and Zillow first.
- [ ] Run the Salary to Afford Calculator and other required upstream analyses.
- [ ] Run the topical ATAGLANCE notebooks.
- [ ] Run DOCOUTPUT and Municipality Summary as appropriate.
- [ ] Coordinate updated mapping inputs with the GIS team.
- [ ] Review generated tables, figures, source notes, and documents for missing values, inconsistent years, and unexpected changes.
- [ ] Confirm that final materials are saved in the deliverables directory.
