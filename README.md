# Economic Realities and Climate Outcomes: A statistical analysis of income inequality and CO2 emissions

This repository houses a statistical analysis project that uses a gamma regression to test whether income inequality (Gini coefficient) is associated with CO2 emissions per capita across 157 countries (2010 to 2019 averages), holding GDP per capita and fossil fuel production per capita constant.

**Read the Blog post here:** [https://ashrcho.github.io/Inequality-CO2-StatAnalysis/reports/blog-post.html]

## Repository structure

```
.
├── README.md
├── _quarto.yml          
├── data/               
│   ├── owid_co2.csv
│   ├── owid_co2.codebook.csv
│   ├── owid_energy.csv
│   ├── owid_energy.codebook.csv
│   └── swiid9_92/
│       └── swiid9_92_summary.csv
├── docs/                
└── reports/
    └── blog-post.qmd
```

## Data

- **CO2 emissions and GDP:** [Our World in Data CO2 dataset](https://github.com/owid/co2-data), built on the Global Carbon Budget, with GDP from the Maddison Project Database 2023.
- **Fossil fuel production:** [Our World in Data energy dataset](https://github.com/owid/energy-data), compiled from the Energy Institute and the U.S. Energy Information Administration.
- **Income inequality:** [Standardized World Income Inequality Database (SWIID) version 9.92](https://fsolt.org/swiid/), summary file, downloaded from the [SWIID download page](https://fsolt.org/swiid/swiid_downloads/).


## Author

Ashwin Chockkalingam

## References

- Bolt, J., & van Zanden, J. L. (2024). Maddison style estimates of the evolution of the world economy: A new 2023 update. *Journal of Economic Surveys*, 1–41.
- Ravallion, M., Heil, M., & Jalan, J. (2000). Carbon emissions and income inequality. *Oxford Economic Papers*, 52(4), 651–669.
- Solt, F. (2020). Measuring income inequality across countries and over time: The Standardized World Income Inequality Database. *Social Science Quarterly*, 101(3), 1183–1199.
