# Hybrid Renewable Energy Microgrid Optimization in Kaduna, Nigeria

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![HOMER Pro](https://img.shields.io/badge/HOMER%20Pro-Energy%20Optimization-blue)
![Energy](https://img.shields.io/badge/Renewable%20Energy-Microgrid%20Design-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project investigates the techno-economic and environmental optimization of hybrid renewable energy microgrids in Kaduna, Nigeria, using HOMER Pro and Python.

The study evaluates conventional diesel-based electricity generation alongside alternative energy systems integrating solar photovoltaic (PV) generation, battery energy storage, diesel backup, and grid connectivity.

Through hourly electricity demand analysis, energy system simulation, economic assessment, and multi-objective optimization, the project identifies cost-effective pathways toward sustainable electricity supply and reduced fossil fuel dependence.

## Key Findings

| Performance Indicator | Result |
|---|---:|
| Annual electricity demand | 650.83 MWh |
| Hourly demand observations | 8,760 |
| Optimized configurations evaluated | 13 |
| Off-grid net present cost reduction | 65.0% |
| Off-grid levelized cost of electricity | $0.242/kWh |
| Annual diesel consumption reduction | 97.43% |
| Optimal off-grid renewable fraction | 97.31% |
| Optimal off-grid simple payback | 2.74 years |
| Optimal off-grid internal rate of return | 37.4% |
| Additional NPC to achieve 100% renewable electricity | $233,248 |

The least-NPC off-grid configuration integrates **530 kW of solar PV, 1,445 kWh of battery storage, a 240 kW diesel generator, and a 188 kW converter**.

## Featured Optimization Result

The Pareto frontier illustrates the trade-off between net present cost and renewable energy penetration across alternative microgrid configurations.

![Pareto Frontier Analysis](figures/scenario_pareto_frontier.png)

The analysis supports engineering decision-making by identifying configurations that balance economic performance and renewable energy integration within the respective simulation scenarios.

## Project Objectives

- Analyze hourly electricity demand and consumption patterns.
- Optimize renewable energy generation and battery storage capacities.
- Evaluate alternative off-grid and grid-connected microgrid architectures.
- Assess capital expenditure, operating costs, NPC, LCOE, IRR, and payback periods.
- Quantify diesel fuel savings and estimated direct CO₂ emission reductions.
- Investigate economic and environmental trade-offs through Pareto analysis.
- Develop engineering recommendations for sustainable microgrid deployment.

## Methodology

The analytical workflow combines HOMER Pro energy system simulation with Python-based data analytics.

| Stage | Activity | Tool |
|---|---|---|
| 1 | Electricity demand assessment and data validation | Python |
| 2 | Microgrid component modelling | HOMER Pro |
| 3 | System sizing and economic optimization | HOMER Pro |
| 4 | Simulation results extraction and processing | Python, Pandas |
| 5 | Techno-economic and environmental assessment | Python |
| 6 | Scenario comparison and Pareto frontier analysis | Python, NumPy |
| 7 | Engineering interpretation and visualization | Matplotlib |
| 8 | Technical documentation and version control | Git, GitHub |

## 1. Electricity Load Profile Analysis

The electricity demand dataset contains 8,760 hourly observations representing a full year of electricity consumption.

The analysis evaluates:

- Annual and daily electricity demand.
- Peak and minimum power demand.
- System load factor.
- Hourly and monthly consumption patterns.
- Load duration characteristics.
- Implications for generation and storage sizing.

### Average Daily Load Profile

![Average Daily Load Profile](figures/average_daily_load_profile.png)

Understanding daily electricity demand variability provides the foundation for selecting appropriate generation capacities, battery storage requirements, and microgrid operating strategies.

The annual electricity demand of approximately 650.83 MWh serves as the reference for the off-grid system assessment.

Additional load profile visualizations, including monthly electricity consumption and the load duration curve, are available in the first analytical notebook and the `figures/` directory.

[Explore Notebook 01 — Load Profile Analysis](notebooks/01_load_profile_analysis.ipynb)

## 2. Microgrid System Design

Three principal microgrid architectures are investigated.

| Model | Configuration | Description |
|---|---|---|
| Model A | Diesel only | Conventional diesel-based electricity generation |
| Model B | Solar PV + Battery + Diesel | Off-grid hybrid renewable energy microgrid |
| Model C | Solar PV + Battery + Grid | Grid-connected hybrid renewable energy microgrid |

### Optimal Component Sizing

![Component Capacity Comparison](figures/component_power_capacity.png)

The component capacity comparison illustrates how renewable energy integration changes the generation and converter requirements of the different microgrid architectures.

Solar PV provides renewable electricity during daylight hours, battery storage balances generation and demand across different periods, while diesel generation or grid connectivity provides supplementary electricity when required.

### System Architecture

| Component | Model A | Model B | Model C |
|---|---:|---:|---:|
| Solar PV (kW) | 0 | 530 | 556 |
| Battery storage (kWh) | 0 | 1,445 | 1,205 |
| Diesel generator (kW) | 240 | 240 | 0 |
| Converter capacity (kW) | 0 | 188 | 262 |
| Grid connection | No | No | Yes |

## 3. Techno-Economic and Environmental Analysis

The economic assessment evaluates the financial implications of transitioning from conventional diesel generation to hybrid renewable energy systems.

### Economic Performance

| Economic Indicator | Model A | Model B | Model C |
|---|---:|---:|---:|
| Capital expenditure ($) | 120,000 | 1,177,949 | 1,005,046 |
| Annual operating cost ($) | 437,898 | 48,446 | 40,696 |
| Simple payback (years) | — | 2.74 | 3.29 |
| Internal rate of return (%) | — | 37.4 | 30.4 |
| Annual diesel consumption (L) | 224,960 | 5,773 | 0 |

Although hybrid renewable energy systems require higher initial capital investment, they significantly reduce dependence on diesel fuel and associated operating expenditure.

The optimized off-grid configuration reduces annual operating costs by approximately 88.9% relative to conventional diesel-only generation.

The original Model C simulation uses different electricity demand and financial reference assumptions. Consequently, its results should not be interpreted as a strictly like-for-like comparison with Models A and B.

### Operating Cost and Diesel Consumption Comparison

<p align="center">
  <img src="figures/operating_cost_comparison.png" width="49%" alt="Annual Operating Cost Comparison">
  <img src="figures/diesel_consumption_comparison.png" width="49%" alt="Annual Diesel Consumption Comparison">
</p>

The integration of solar PV and battery storage substantially reduces annual operating costs and diesel consumption.

### Environmental Performance

The environmental assessment focuses on:

- Renewable energy penetration.
- Reduction in annual diesel consumption.
- Estimated direct CO₂ emission reductions.
- Reduced dependence on fossil fuel-based electricity generation.

| Environmental Indicator | Diesel-Only System | Optimized Off-Grid Hybrid |
|---|---:|---:|
| Annual diesel consumption | 224,960 L | 5,773 L |
| Renewable fraction | 0% | 97.31% |
| Annual diesel savings | — | 219,187 L |
| Diesel consumption reduction | — | 97.43% |

These results demonstrate the potential of hybrid renewable energy systems to reduce fossil fuel dependence and direct combustion-related emissions.

[Explore Notebook 02 — Techno-Economic Analysis](notebooks/02_techno_economic_analysis.ipynb)

## 4. Scenario Analysis and Multi-Objective Optimization

A total of 13 optimized system configurations are evaluated, comprising five off-grid and eight grid-connected alternatives.

The analysis considers:

- Net present cost ranking.
- Levelized cost of electricity.
- Renewable energy fraction.
- Optimal generation and storage capacities.
- Grid electricity exchange.
- Pareto-efficient system configurations.

### Off-Grid Optimization Results

| Configuration | NPC ($M) | LCOE ($/kWh) | Renewable Fraction |
|---|---:|---:|---:|
| **PV + Battery + Diesel** | **1.702** | **0.242** | **97.31%** |
| PV + Battery | 1.935 | 0.275 | 100% |
| Diesel + Battery | 4.111 | 0.584 | 0% |
| PV + Diesel | 4.588 | 0.652 | 4.69% |
| Diesel Only | 4.858 | 0.690 | 0% |

The PV–battery–diesel configuration achieves the lowest net present cost among the evaluated off-grid alternatives.

### Grid-Connected Optimization Results

| Configuration | NPC ($M) | LCOE ($/kWh) |
|---|---:|---:|
| **PV + Battery + Grid** | **1.339** | 0.160 |
| PV + Battery + Diesel + Grid | 1.443 | 0.172 |
| PV + Grid | 1.926 | **0.144** |
| PV + Diesel + Grid | 2.022 | 0.152 |
| Grid Only | 3.521 | 0.500 |
| Battery + Grid | 3.529 | 0.501 |
| Diesel + Grid | 3.582 | 0.509 |
| Diesel + Battery + Grid | 3.590 | 0.510 |

The grid-connected optimization results demonstrate that the configuration with the lowest net present cost does not necessarily have the lowest levelized cost of electricity.

Grid electricity exchanges and differences in energy delivered must be considered when interpreting these results.

The subsequent Model C optimization export also differs from the original Model C simulation report. Both sets of results are retained separately to preserve result traceability.

### Net Present Cost Ranking

![Net Present Cost Ranking](figures/scenario_npc_ranking.png)

The NPC ranking illustrates the lifecycle economic performance of the 13 evaluated microgrid configurations.

Within the off-grid scenario, integrating solar PV and battery storage reduces net present cost by approximately 65% relative to conventional diesel-only generation.

Off-grid and grid-connected results are interpreted within their respective simulation assumptions rather than treated as strictly equivalent investment alternatives.

### Pareto Frontier Analysis

Pareto analysis identifies non-dominated system configurations based on net present cost and renewable energy penetration.

This approach supports engineering decisions where multiple objectives must be considered, including:

- Minimizing lifecycle system costs.
- Maximizing renewable energy penetration.
- Reducing fossil fuel dependence.
- Identifying economically efficient system architectures.

### The Cost of Achieving 100% Renewable Electricity

| Indicator | Least-NPC Hybrid System | Fully Renewable System |
|---|---:|---:|
| Solar PV capacity (kW) | 530 | 857 |
| Battery capacity (kWh) | 1,445 | 1,722 |
| Diesel generator capacity (kW) | 240 | 0 |
| Renewable fraction (%) | 97.31 | 100 |
| NPC ($M) | 1.702 | 1.935 |
| LCOE ($/kWh) | 0.242 | 0.275 |

Increasing the off-grid renewable fraction from 97.31% to 100% requires:

- An additional 327 kW of solar PV capacity.
- An additional 277 kWh of battery storage.
- Approximately $233,248 in additional net present cost.
- Approximately 13.8% higher LCOE.

These results demonstrate the importance of balancing renewable energy penetration, system sizing, and lifecycle costs rather than maximizing renewable penetration alone.

Additional grid electricity exchange visualizations and scenario reconciliation results are available in the third analytical notebook.

[Explore Notebook 03 — Scenario Analysis and Optimization](notebooks/03_scenario_analysis_and_optimization.ipynb)

## Engineering Recommendations

The least-NPC off-grid configuration identified in this study combines solar PV, battery energy storage, and diesel backup.

The findings support the following engineering recommendations:

- Prioritize solar PV and battery integration to reduce diesel dependence.
- Retain appropriately sized dispatchable backup where required.
- Optimize battery capacity based on lifecycle economics and operational requirements.
- Evaluate grid-connected alternatives using consistent demand and tariff assumptions.
- Consider Pareto-efficient configurations when balancing economic and environmental objectives.
- Validate component replacement schedules and reliability constraints before implementation.
- Assess the incremental cost of achieving higher renewable energy penetration.
- Conduct formal parameter sensitivity analysis before making final investment and deployment decisions.

## Tools and Technologies

| Tool | Application |
|---|---|
| HOMER Pro 3.18.5 | Energy system modelling, simulation, and optimization |
| Python | Data processing and engineering analysis |
| Pandas | Dataset manipulation and simulation results processing |
| NumPy | Numerical computations |
| Matplotlib | Engineering data visualization |
| Jupyter Notebook | Reproducible analytical workflow |
| Microsoft Excel | Tabular data inspection |
| Git and GitHub | Version control and project documentation |

## Repository Structure

```text
Hybrid-Renewable-Energy-Microgrid-Optimization-in-Kaduna-Nigeria/
│
├── data/
│   └── kaduna_hourly_load.csv
│
├── figures/
│   ├── average_daily_load_profile.png
│   ├── battery_capacity_comparison.png
│   ├── capital_cost_comparison.png
│   ├── component_power_capacity.png
│   ├── daily_energy_demand.png
│   ├── diesel_consumption_comparison.png
│   ├── direct_diesel_co2_comparison.png
│   ├── generation_comparison.png
│   ├── hourly_load_profile.png
│   ├── load_duration_curve.png
│   ├── monthly_energy_demand.png
│   ├── operating_cost_comparison.png
│   ├── scenario_grid_exchange.png
│   ├── scenario_npc_ranking.png
│   └── scenario_pareto_frontier.png
│
├── models/
│   ├── model_A_diesel_only.homer
│   ├── model_B_pv_battery_diesel.homer
│   └── model_C_pv_battery_grid.homer
│
├── notebooks/
│   ├── 01_load_profile_analysis.ipynb
│   ├── 02_techno_economic_analysis.ipynb
│   └── 03_scenario_analysis_and_optimization.ipynb
│
├── reports/
│   ├── Kaduna_Microgrid_Technical_Report.docx
│   ├── Kaduna_Microgrid_Technical_Report.pdf
│   └── homer_reports/
│       ├── model_A_diesel_only.docx
│       ├── model_B_pv_battery_diesel.docx
│       ├── model_C_pv_battery_grid.docx
│       ├── model_B_alternative_scenario.docx
│       └── model_C_alternative_scenario.docx
│
├── results/
│   ├── optimization/
│   │   ├── model_B_optimization.csv
│   │   └── model_C_optimization.csv
│   ├── load_profile_summary.csv
│   ├── monthly_energy_demand.csv
│   ├── model_comparison.csv
│   ├── scenario_optimization_summary.csv
│   ├── fully_renewable_tradeoff.csv
│   └── scenario_reconciliation.csv
│
├── .gitignore
├── requirements.txt
└── README.md
```

The structure above represents the complete local project. Original examination datasets, HOMER Pro simulation files, optimization exports, and supporting reports may be retained locally where publication permissions are restricted.

## Analysis Notebooks

| Notebook | Description |
|---|---|
| [01 — Load Profile Analysis](notebooks/01_load_profile_analysis.ipynb) | Electricity demand assessment, data validation, consumption patterns, and load duration analysis |
| [02 — Techno-Economic Analysis](notebooks/02_techno_economic_analysis.ipynb) | Technical, economic, and environmental performance comparison of three principal microgrid configurations |
| [03 — Scenario Analysis and Optimization](notebooks/03_scenario_analysis_and_optimization.ipynb) | Alternative system configurations, Pareto analysis, grid energy exchange, and engineering trade-offs |

The notebooks follow a sequential analytical workflow, reusing previously generated results to avoid redundant calculations and visualizations.

## Technical Reports and Supporting Documentation

### Comprehensive Technical Report

The technical report consolidates the research methodology, HOMER Pro simulation results, Python-based analysis, engineering recommendations, and study limitations.

- [Read the Full Technical Report (PDF)](reports/Kaduna_Microgrid_Technical_Report.pdf)
- [Download the Editable Technical Report (Word)](reports/Kaduna_Microgrid_Technical_Report.docx)

### Original HOMER Pro Simulation Reports

The original HOMER Pro reports provide supporting evidence for the simulation results, system architectures, component sizing, economic performance, and alternative optimization scenarios.

| Report | Description |
|---|---|
| `model_A_diesel_only.docx` | Conventional diesel-only reference system |
| `model_B_pv_battery_diesel.docx` | Optimized off-grid hybrid renewable energy system |
| `model_C_pv_battery_grid.docx` | Optimized grid-connected renewable energy system |
| `model_B_alternative_scenario.docx` | Alternative off-grid simulation scenario |
| `model_C_alternative_scenario.docx` | Alternative grid-connected simulation scenario |

These reports are organized in the `reports/homer_reports/` directory of the complete local project and support technical validation, result traceability, and reproducibility.

### HOMER Pro Simulation Models

The original `.homer` files preserve the energy system configurations, component specifications, simulation assumptions, and optimization settings.

| Model File | Description |
|---|---|
| `model_A_diesel_only.homer` | Diesel-based reference configuration |
| `model_B_pv_battery_diesel.homer` | Off-grid solar PV, battery, and diesel configuration |
| `model_C_pv_battery_grid.homer` | Grid-connected solar PV and battery configuration |

HOMER Pro is required to open and reproduce the original energy system simulations.

## Installation and Reproducibility

### 1. Clone the Repository

```bash
git clone https://github.com/damisar/Hybrid-Renewable-Energy-Microgrid-Optimization-in-Kaduna-Nigeria.git
```

### 2. Navigate to the Project Directory

```bash
cd Hybrid-Renewable-Energy-Microgrid-Optimization-in-Kaduna-Nigeria
```

### 3. Install Required Python Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Execute the Analysis

Run the notebooks sequentially:

1. `01_load_profile_analysis.ipynb`
2. `02_techno_economic_analysis.ipynb`
3. `03_scenario_analysis_and_optimization.ipynb`

The notebooks generate analytical figures and processed results within the corresponding project directories.

Full reproduction requires access to the original electricity demand dataset and HOMER Pro optimization exports. Where these files are not publicly available, the executed notebooks and published technical report provide a record of the analytical results.

## Study Limitations

- The hourly demand dataset does not contain explicit timestamps; a sequential non-leap-year calendar is assumed.
- Some simulation scenarios use different electricity demand and financial reference assumptions.
- Differences between reported system-level and component-level costs require further investigation.
- Battery replacement schedules require additional validation.
- Direct diesel CO₂ emissions are estimated and do not represent complete lifecycle emissions.
- Grid-related emissions are not fully quantified.
- The original sensitivity input values are unavailable; therefore, the study presents scenario and Pareto analysis rather than formal parameter sensitivity analysis.
- The results represent modelled system performance and require further site-specific validation before practical implementation.

## Future Research and Development

Potential extensions of this project include:

- Sensitivity analysis of diesel fuel prices and electricity tariffs.
- Assessment of battery capital cost and degradation.
- Evaluation of solar resource uncertainty.
- Analysis of discount rate and financing scenarios.
- Reliability assessment under grid outages.
- Investigation of alternative energy storage technologies.
- Integration of machine learning-based electricity demand and solar generation forecasting.
- Optimization under uncertain electricity demand and renewable energy availability.

## Technical Competencies Demonstrated

- Renewable energy system modelling
- Microgrid design and optimization
- Solar photovoltaic system sizing
- Battery energy storage sizing
- Energy economics and lifecycle cost assessment
- Multi-objective decision analysis
- Pareto frontier analysis
- Electricity demand assessment
- Environmental performance evaluation
- Python-based energy data analytics
- Engineering data visualization
- Engineering documentation and reproducible research
- Git-based version control

## Conclusion

Hybrid renewable energy microgrids offer a promising pathway toward reducing electricity generation costs and fossil fuel dependence.

For the Kaduna case study, the optimized off-grid PV–battery–diesel configuration achieves:

- **97.31% renewable energy penetration.**
- **97.43% reduction in annual diesel consumption.**
- **65.0% reduction in net present cost.**
- **88.9% reduction in annual operating costs.**
- **$0.242/kWh levelized cost of electricity.**

The analysis also demonstrates that achieving 100% renewable electricity requires additional generation and storage investment, highlighting the trade-offs between environmental objectives and economic performance.

The results emphasize the value of combining energy system simulation, economic optimization, and data analytics to support sustainable energy engineering decisions.

## Author

**Rasaq Oluwasegun Damisa**

Research Interests: Renewable Energy Systems, Energy System Optimization, Energy Data Analytics, and Sustainable Energy Transition.

[GitHub Profile](https://github.com/damisar)