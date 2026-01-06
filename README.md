# Seoul Transit EDA · SMU AI+X Basic

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Course](https://img.shields.io/badge/SMU-AI%2BX%20Basic-8a63d2?style=flat-square)](https://www.smu.ac.kr/)

Exploratory analysis of **Seoul public-transit and mobility data** to find districts that likely need additional bus routes.

> **Course project** · Sangmyung University, AI+X Basic (2023)  
> Team project — data cleaning, EDA, and presentation deck included.

<p align="center">
  <img src="assets/cover.png" alt="Project cover" width="720"/>
</p>

## Problem

Which Seoul districts look **under-served by bus infrastructure** relative to population, mobility, and business activity?

## What we did

1. Compared bus stops and routes **by district**
2. Cleaned and explored **monthly mobility** flows
3. Joined **population statistics** and **business-type** data
4. Ran **univariate / multivariate** analysis across datasets
5. Summarized findings in a slide deck (`AI+X_EDA_SeoulTrans.pptx`)

## Dataset

[Seoul Living Migration / 생활이동](https://data.seoul.go.kr/dataVisual/seoul/seoulLivingMigration.do) (open data)

| File | Role |
|------|------|
| `bus_station.csv` | Stop / route counts by district |
| `seoul_moving_month.csv` | Monthly mobility volume |
| `seoul_people.csv` | Population by district |
| `business_type.csv` | Business mix by district |

> CSV files are not in this repo (size / licensing). Download from the course data bundle or Seoul open-data portal.

## Repository layout

```
EDA_conclusion.ipynb      # main analysis notebook
AI+X_EDA_SeoulTrans.pptx  # final presentation
assets/                   # figures for README
```

## Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook EDA_conclusion.ipynb
```

## Preview

<p align="center">
  <img src="assets/preview1.png" alt="EDA preview 1" width="520"/>
  <br/>
  <img src="assets/preview2.png" alt="EDA preview 2" width="520"/>
</p>

## Author

**Suko Jim** · Human-Centered AI Engineering, Sangmyung University
