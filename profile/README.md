<!-- Public since 22 December 2026. The open points are listed in the README at the top of this repository. -->

# UNICEF-Analytics on GitHub

UNICEF-Analytics is the GitHub site of the Chief Statistician Office and the Data and Analytics
Section of UNICEF's [Office of Strategy and Evidence – Innocenti](https://www.unicef.org/innocenti/),
in Florence, Italy. Here we publish the code behind our statistics on children: tools to get the
data, the methods behind our estimates, and software we build with partners. You will see it as
`unicef-drp` in web addresses. Other UNICEF teams publish at
[github.com/unicef](https://github.com/unicef).

***Not yet a member?*** Members can open our private repositories and our Discussions forum. UNICEF
colleagues can ask to join through the [contact form](https://data.unicef.org/contact/) on data.unicef.org.

On this page: [get data](#get-unicef-data-in-a-few-lines) · [GeoSight and GeoRepo](#geosight-and-georepo) ·
[repositories](#our-repositories) · [handbooks](#our-handbooks) ·
[take part](#take-part) ·
[licence](#licence-and-legal-notice)

## Our mission

UNICEF, the United Nations agency for children, works to protect the rights of every child,
especially the most disadvantaged and those hardest to reach. Data show where children are being
left behind, and open code lets others check and reuse how those data are produced. Find out more
at [unicef.org](https://www.unicef.org/) and explore the data at
[data.unicef.org](https://data.unicef.org/).

## Get UNICEF data in a few lines

[`unicefData`](https://github.com/unicef-drp/unicefData) downloads indicators from the UNICEF Data
Warehouse. It is published on CRAN for R, on PyPI for Python and on SSC for Stata. This example
fetches the under-five mortality rate for Albania, the United States and Brazil from 2015 to 2023.

R:

```r
install.packages("unicefData")
library(unicefData)
df <- unicefData(
  indicator = "CME_MRY0T4",
  countries = c("ALB", "USA", "BRA"),
  year = "2015:2023"
)
```

Python:

```python
# Install it first: pip install unicefdata
from unicefdata import unicefData
df = unicefData(
    indicator="CME_MRY0T4",
    countries=["ALB", "USA", "BRA"],
    year="2015:2023",
)
```

Stata:

```stata
ssc install unicefdata
unicefdata, indicator(CME_MRY0T4) countries(ALB USA BRA) year(2015:2023) clear
```

Each call returns one row per country and year, 27 rows here. In R and Python the first rows look
like this, with a few of the 21 columns:

| iso3 | country | period | indicator | value | lower_bound | upper_bound |
|---|---|---|---|---|---|---|
| ALB | Albania | 2015 | CME_MRY0T4 | 9.59 | 9.23 | 9.96 |
| ALB | Albania | 2016 | CME_MRY0T4 | 9.40 | 9.05 | 9.78 |
| ALB | Albania | 2017 | CME_MRY0T4 | 9.34 | 8.98 | 9.73 |

The value is deaths per 1,000 live births, rounded here to two decimals, as downloaded on
22 December 2026.

To find other indicators, run `search_indicators("mortality")` in R or Python, or
`unicefdata, search(mortality)` in Stata.

## GeoSight and GeoRepo

Two open-source platforms for maps and boundaries. They work as a pair: GeoSight draws its maps on
the boundaries that GeoRepo keeps.

- [`GeoSight-OS`](https://github.com/unicef-drp/GeoSight-OS): GeoSight is UNICEF's web platform to
  show and analyse indicators on maps. It makes geospatial data easy to reach and to share, in
  support of risk-informed programming. Read the
  [documentation](https://unicef-drp.github.io/GeoSight-OS-Documentation/).
- [`GeoRepo-OS`](https://github.com/unicef-drp/GeoRepo-OS): GeoRepo is UNICEF's platform to store
  administrative boundaries and to harmonise them as they change over time. Read the
  [documentation](https://unicef-drp.github.io/GeoRepo-OS/).
- [`georepo-data`](https://github.com/unicef-drp/georepo-data): boundaries exported from GeoRepo as
  GeoJSON files, for those who want the files without calling GeoRepo.

## Our repositories

Our six main repositories are pinned just below this page: they cover data access, shared libraries,
statistics for AI assistants, maps, boundaries and survey geocoding. Others worth knowing follow. The
[Repositories tab](https://github.com/orgs/unicef-drp/repositories?type=public) lists them all, and
you can browse by topic:
[child mortality](https://github.com/search?q=org%3Aunicef-drp+topic%3Achild-mortality+fork%3Atrue&type=repositories) ·
[nutrition](https://github.com/search?q=org%3Aunicef-drp+topic%3Anutrition+fork%3Atrue&type=repositories) ·
[household surveys](https://github.com/search?q=org%3Aunicef-drp+topic%3Ahousehold-survey+fork%3Atrue&type=repositories) ·
[SDMX (Statistical Data and Metadata eXchange)](https://github.com/search?q=org%3Aunicef-drp+topic%3Asdmx+fork%3Atrue&type=repositories) ·
[geospatial](https://github.com/search?q=org%3Aunicef-drp+topic%3Ageospatial+fork%3Atrue&type=repositories) ·
[disaster preparedness](https://github.com/search?q=org%3Aunicef-drp+topic%3Adisaster-preparedness+fork%3Atrue&type=repositories).

**Data and tools**

- [`datalib-unicef`](https://github.com/unicef-drp/datalib-unicef): manage versioned, citable survey
  microdata in Stata, R and Python. It ships no data.
- [`igrowup_update`](https://github.com/unicef-drp/igrowup_update): an update of the prevalence
  module of IGROWUP, the World Health Organization's Stata macro for its child growth standards,
  used for child malnutrition estimates.

**Emergencies and climate**

- [Global Child Hazard Database](https://gchd.unicef.org/) (GCHD): an open database of children's
  exposure to hazards such as floods, droughts, heatwaves and fires, at national and subnational
  levels. Its code is at [`unicef/GCHD`](https://github.com/unicef/GCHD), in UNICEF's main account.
- [`Ahead-of-the-Storm`](https://github.com/unicef-drp/Ahead-of-the-Storm): a dashboard that shows
  hurricane forecasts and the risk to people, schools, health centres and infrastructure.
- [`Ahead-of-the-Storm-DATAPIPELINE`](https://github.com/unicef-drp/Ahead-of-the-Storm-DATAPIPELINE):
  the pipeline that prepares the dashboard's impact data.
- [`TC-ECMWF-Forecast-Pipeline`](https://github.com/unicef-drp/TC-ECMWF-Forecast-Pipeline): a
  pipeline that downloads and processes tropical cyclone ensemble forecasts from the European Centre
  for Medium-Range Weather Forecasts (ECMWF).

**Estimates and reports**

- [`CME-UN-IGME-Subnational-Estimates`](https://github.com/unicef-drp/CME-UN-IGME-Subnational-Estimates):
  the R pipeline for the subnational child mortality estimates of the United Nations Inter-agency
  Group for Child Mortality Estimation (UN IGME).
- [`under-five-mortality-risk-factors`](https://github.com/unicef-drp/under-five-mortality-risk-factors):
  the analyses and charts behind the report *An Uneven Chance of Survival*.
- [`Shiny_regional_aggregate`](https://github.com/unicef-drp/Shiny_regional_aggregate): an R package
  and Shiny app to calculate regional aggregates.

## Our handbooks

Two handbooks explain how we work. Both are free to read online.

- [The DW Handbook](https://unicef-drp.github.io/DW-Production/): for readers who want to know how
  our regional and global aggregates are built. It is a methodology guide for UNICEF's
  child-indicator data warehouse (DW), which builds the aggregates published on
  [data.unicef.org](https://data.unicef.org/).
- [The CSO Handbook](https://unicef-drp.github.io/cso-toolkit/handbook/): for analysts who write R,
  Python or Stata. It documents reproducible analytics with [`cso-toolkit`](https://github.com/unicef-drp/cso-toolkit), the libraries
  of UNICEF's Chief Statistician Office (CSO), one each for [R](https://github.com/unicef-drp/cso-toolkit/tree/develop/r),
  [Python](https://github.com/unicef-drp/cso-toolkit/tree/develop/python) and
  [Stata](https://github.com/unicef-drp/cso-toolkit/tree/develop/stata).

## Take part

| If you want to | Go to |
|---|---|
| Ask a question or report a bug | The Issues tab of the repository it is about. |
| Contribute code or documentation | Our [contributing guide](https://github.com/unicef-drp/.github/blob/main/CONTRIBUTING.md). A repository that has its own `CONTRIBUTING.md` follows that file instead. |
| Know what we expect of everyone | Our [Code of Conduct](https://github.com/unicef-drp/.github/blob/main/CODE_OF_CONDUCT.md). |
| Talk with other members | Our [Discussions](https://github.com/orgs/unicef-drp/discussions) forum, which only members can open. UNICEF colleagues can ask to join: see ["Not yet a member?"](#unicef-analytics-on-github) at the top of this page. |
| Report a vulnerability | Our [security policy](https://github.com/unicef-drp/.github/blob/main/SECURITY.md). Do not report it in a public issue. |
| Reach us about anything else | Use the [contact form](https://data.unicef.org/contact/) on data.unicef.org. |

Never put personal data, survey microdata or passwords in an issue or a pull request.

## Licence and legal notice

The `LICENSE` file in each repository states the terms for that repository. A repository with no
`LICENSE` file has not been licensed yet: open an issue there to ask. Our default for new code is the
[MIT License](https://opensource.org/license/mit), with copyright held by the United Nations
Children's Fund (UNICEF), and for documentation the
[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) licence.

Data that you reach through this software stay under the terms of the organisation that provides
them.

Nothing in or relating to these repositories or their licences will be deemed a waiver, express or
implied, of any of the privileges and immunities of the United Nations, including its subsidiary
organs, pursuant to the Convention on the Privileges and Immunities of the United Nations, 1946, or
otherwise.

The licences give no right to use the name or emblem of UNICEF or of the United Nations. Using our
code does not mean that UNICEF endorses you, your organisation or your product.

The software is provided as it is, with no commitment to support or maintain it. The content of
these repositories does not necessarily reflect the official position of UNICEF. Maps and boundaries
do not reflect a position by UNICEF on the legal status of any country or territory or the
delimitation of any frontiers.
