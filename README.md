# Data Science and Engineering Portfolio

**Name:** Maria Leonor Carvalho

**Degree:** MSc in Data Science and Engineering, Faculty of Engineering, University of Porto (FEUP)

**Previous degree:** BSc in Bioinformatics, Faculty of Sciences, University of Porto (FCUP), see my [Bioinformatics Portfolio](https://github.com/LeonorCarv/bioinformatics-portfolio)

Welcome to my Data Science portfolio. This repository contains the projects I am completing during my master's degree, organised by year and course. Each project has its own folder with a README that describes the research questions, data, methods and main results, as well as instructions to reproduce the analysis. The portfolio covers data preparation, statistical inference and data visualization in Python and R, database design and SQL, and data warehousing with dimensional modelling, ETL and business intelligence dashboards. It will be updated as the degree progresses.

## Projects

### Year 1

| Course | Project | Tools | Folder |
|---|---|---|---|
| Data Visualization and Preparation | Rent burden and money left at the end of the month in Lisbon and in the main destinations of Portuguese emigration (group project) | R, ggplot2, sf, patchwork | [Data-Visualization-and-Preparation](year-1/Data-Visualization-and-Preparation) |
| Fundamentals of Data Science and Engineering - Statistics | Human influence in rural wildfire ignitions in four Portuguese municipalities, before and after 2017 (group project) | Python, pandas, SciPy, statsmodels | [Statistics](year-1/Fundamentals-of-Data-Science-and-Engineering/Statistics) |
| Fundamentals of Data Science and Engineering - Databases | Data model for a conference support system (core system, paper submission and review, proceedings and publication), from the UML class diagram to the relational model and its implementation with integrity constraints, triggers and queries (group project) | UML, PostgreSQL, SQL, PL/pgSQL | [Database](year-1/Fundamentals-of-Data-Science-and-Engineering/Database) |
| Data Warehouses | Data warehouse of interventional clinical trials from ClinicalTrials.gov (AACT), covering oncology, neurology, cardiovascular and infectious diseases from 2012 to 2024. Kimball dimensional model with three fact tables, conformed dimensions and weighted bridge tables, an ETL pipeline with logged data cleaning and automatic checks, analytical queries and a Power BI dashboard (group project) | PostgreSQL, SQL, Power BI | [Data-Warehouses](year-1/Data-Warehouses) |

## Repository structure

```
data-science-engineering-portfolio/
├── README.md
└── year-1/
    ├── Data-Visualization-and-Preparation/
    ├── Data-Warehouses/
    └── Fundamentals-of-Data-Science-and-Engineering/
        ├── Database/
        └── Statistics/
```

## Skills

- **Programming:** Python (pandas, NumPy, SciPy, statsmodels, scikit-learn, matplotlib, seaborn), R (tidyverse, ggplot2), SQL (PostgreSQL, PL/pgSQL)
- **Databases:** conceptual modelling with UML, mapping to the relational model, integrity constraints and triggers, analytical queries
- **Data warehousing:** dimensional modelling (fact tables, conformed, junk and role-playing dimensions, bridge tables), ETL pipelines with data quality checks, OLAP queries (ROLLUP, CUBE, window functions, drill-across)
- **Statistics:** descriptive statistics, hypothesis testing, ANOVA, regression
- **Data preparation:** cleaning, integration and harmonisation of data from several public sources (OECD, Eurostat, ICNF, ClinicalTrials.gov)
- **Data visualization:** static figures for publication, maps and multi-panel compositions, interactive dashboards in Power BI