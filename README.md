# Spring Hill Public Engagement Materials  

Server location: G:\3-GitHub\Spring-Hill-Public-Engagement-Materials

## Overview

This repository contains the data processing, analysis, mapping inputs, and document generation workflows used to produce public engagement materials for Spring Hill, Tennessee. The materials include demographic, housing, employment, affordability, and land use analyses for Spring Hill and its surrounding counties, Maury and Williamson.

## Getting Started

Clone the repository and open the repository root in Visual Studio Code. An `environment.yml` is included, create the environment using `conda env create -f environment.yml` and then select this as the Python environment and Jupyter notebook kernel. Users will need access to the G drive where the Census database and Woods and Poole databases are stored, as well as the folder that corresponds directly to this repository: G:\3-GitHub\Spring-Hill-Public-Engagement-Materials

## Notebook Execution Order

Notebooks are not entirely independent. Several generate intermediate datasets that are used by subsequent notebooks. When refreshing the entire project, use the following sequence.

| Step | Notebook(s) | Purpose and dependencies |
| --- | --- | --- |
| 1 | ACS | Processes American Community Survey data for downstream analyses. Run first. |
| 1 | Zillow | Processes housing market data for downstream analyses. Run first. |
| 2 | Salary to Afford Calculator | Calculates housing affordability metrics. Run after Zillow and ACS, but before the ATAGLANCE notebooks. |
| 2 | Degrees of Vulnerability | Generates data for GIS mapping. Run after ACS. |
| 2 | Employment by Block | Generates block-level employment data for GIS mapping. |
| 2 | Population and Housing Units by Block | Generates block-level population and housing unit data for GIS mapping. |
| 2 | Land Use by Parcel and County | Generates land use data for GIS mapping and At a Glance posters. Run before the ATAGLANCE notebooks. |
| Optional | Woods and Poole | Examines county-level population estimates. This is an exploratory notebook rather than a required production step. |
| 3 | ATAGLANCE topical notebooks | Prepare topic-specific statistics and materials for the At a Glance posters. Run after upstream data processing and the Salary to Afford Calculator. |
| 4 | DOCOUTPUT | Generates document outputs using the materials prepared by the topical ATAGLANCE notebooks. Run last in the poster production workflow. |
| Independent | Municipality Summary | Generates its own output directly and does not require DOCOUTPUT. Review its input paths before running. |

## Data Availability and Outstanding Inputs

Most materials required to (re)produce the analyses are already available. The following inputs require additional attention:

| Notebook | Outstanding input |
| --- | --- |
| `ATAGLANCE_LANDUSE` | GIS-derived surface data referenced by the notebook. Coordinate with the GIS team to obtain to create these inputs. I left what Kurtis created for the JLUS project in the ATAGLANCE_LANDUSE notebook for reference but didn't include it in the document output. |
| `ATAGLANCE_POPULATION` | Interim-year Spring Hill population estimates from UrbanSIM. Obtain the appropriate estimates and confirm the years and input paths. I included the process you would follow in ATAGLANCE_POPULATION but in the download on the survery the interim years aren't available to match what is requested for the counties. |

Top employer information can be obtained from the [Tennessee Department of Economic and Community Development (TNECD) County Profiles](https://tnecd.com/county-profiles/).  

## Updating ACS Data

The existing workflow uses the 2020–2024 ACS five-year estimates. When the 2021–2025 ACS five-year estimates become available in the Census SQLite database (someone will have to do that, they come out after Joanna leaves), update the relevant database table references, input paths, and citations in the following notebooks:

- [ ] `ACS`
- [ ] `Degrees of Vulnerability`
- [ ] `Salary to Afford Calculator`
- [ ] `ATAGLANCE_HOUSING`
- [ ] `ATAGLANCE_HOUSING_SH`
- [ ] `ATAGLANCE_POPULATION`

Update ACS vintage references in chart labels, source notes, tables, and generated documents where applicable. Rerun the upstream notebooks and regenerate downstream deliverables so that outputs do not inadvertently mix ACS vintages.

## Methodological Note: Spring Hill Housing Unit Change

`ATAGLANCE_HOUSING_SH` includes a housing unit change metric that compares Decennial Census data with an ACS five-year estimate.

The Census Bureau's Population Estimates Program (PEP) does not produce housing unit estimates at the subcounty level, so the ACS was used as the closest available alternative for Spring Hill. The source difference is explicitly cited in the existing materials.

The Decennial Census is a point-in-time count, whereas the ACS five-year estimate represents a period estimate and the Bureau doesn't recommend to compare them. You all can decide what to do there.  

## GIS Team Deliverables

The following notebooks prepare data intended for mapping by the GIS team:

- Degrees of Vulnerability
- Employment by Block
- Population and Housing Units by Block
- Land Use by Parcel and County
The geodatabase is here: "G:\3-GitHub\Spring-Hill-Public-Engagement-Materials\1-data\3-processed\SHRISING_PUBLICENGAGEMENT.gdb"

## Final Deliverables

Completed deliverables are located at:

```text
G:\3-GitHub\Spring-Hill-Public-Engagement-Materials\4-deliverables
```

## Documentation  

Documentation for Salary to Afford is here: G:\3-GitHub\Spring-Hill-Public-Engagement-Materials\5-documentation  

Documentation for the DOV is stored in its own repository as this product is used so often: https://github.com/Greater-Nashville-Regional-Council/Degrees-of-Vulnerability, G:\3-GitHub\Degrees-of-Vulnerability  


