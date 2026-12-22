# CR2 Wildfire Health Research

Code for the studies of the [Center for Climate and Resilience Research (CR2)](https://www.cr2.cl) on wildfire smoke, air quality and healthcare use in central Chile, centred on the February 2024 Valparaíso megafire. The studies use healthcare records from Bupa Chile and the public health network, together with public air quality, meteorological and wildfire data.

## Repositories

| Year | Repository | Study | Status |
|---|---|---|---|
| 2025 | [arimax-wildfire-pm25](https://github.com/CR2-Wildfire-Health-Research/arimax-wildfire-pm25) | ARIMAX estimation of the wildfire-attributable fraction of PM<sub>2.5</sub> in Viña del Mar, 2019–2024 | Manuscript |
| 2025 | [its-wildfire-outpatient](https://github.com/CR2-Wildfire-Health-Research/its-wildfire-outpatient) | Interrupted time series of scheduled outpatient consultations in the Bupa network (Valparaíso and Santiago) | Manuscript |
| 2026 | [its-wildfire-ed-hosp](https://github.com/CR2-Wildfire-Health-Research/its-wildfire-ed-hosp) | Interrupted time series, risk profiles and heterogeneity of emergency visits and hospitalizations at a private hospital in Viña del Mar | Report (private) |
| 2026 | [its-wildfire-ed-public](https://github.com/CR2-Wildfire-Health-Research/its-wildfire-ed-public) | Interrupted time series of emergency care at two public hospitals in Valparaíso and Viña del Mar (public DEIS data) | Report |

## Reports

**2025 · Final report** (in Spanish): *Efecto del megaincendio de Viña del Mar y Valparaíso 2024 en las atenciones diarias realizadas en Bupa-Chile*. CR2, 20 January 2026.

[![Read the report (PDF)](https://img.shields.io/badge/Read_the_report-PDF-c0392b?style=for-the-badge)](https://www.cr2.cl/wp-content/uploads/2026/01/Informe_Final_BUPA.pdf)

## Common structure

All repositories follow the same layout:

```text
<repository>/
├── README.md        study summary, data sources and how to reproduce it
├── LICENSE          MIT
├── code/
│   ├── 00_*.R       settings and shared functions
│   └── 01_*.R ...   analysis scripts, numbered in order of execution
├── data/            not shared (see data/README.md)
│   ├── raw/         input files
│   ├── processed/   intermediate datasets
│   └── output/      model objects
└── results/
    ├── tables/NN_<script>/    CSV tables, one folder per script
    └── figures/NN_<script>/   PNG figures, one folder per script
```

**Conventions**

- Scripts are run from the repository root, in numerical order.
- Each script starts with a header that states its purpose, required scripts, inputs and outputs.
- Comments and documentation are in English.
- Tables and figures are named after the paper or report item they correspond to (for example, `TableS3_stationarity.csv`).

## Data

Healthcare records belong to the participating healthcare providers and contain confidential patient information, so they are never uploaded. Public data (air quality, meteorology, wildfire records, DEIS emergency care) are included when a repository relies only on them, as in `arimax-wildfire-pm25` and `its-wildfire-ed-public`. Each `data/` folder has a `README.md` that describes the expected files and their sources.

## Team

**Principal investigators:** Estela Blanco and Karla Yohannessen

**Associate researchers:** Valentina Aguayo, Ismael Bravo, Nimsi Pastén and Francisca Vásquez-Estay

With collaborators from Bupa Chile and the University of California, San Diego.

## Funding

Center for Climate and Resilience Research (CR2), funded through the Actividades de Interés Nacional (AIN) program, and FONDECYT grant 11240322.
