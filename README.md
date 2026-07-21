# Comparative Assessment of Hydrogen Storage Technologies for Future Transport Applications

A quantitative techno-economic assessment of compressed hydrogen, liquid hydrogen, and metal hydride storage systems for two transport applications: a fuel-cell passenger car and a heavy-goods truck.

**Independent engineering project exploring hydrogen storage technologies for future transport applications.**

## Project Motivation

Hydrogen is increasingly being considered as a low-carbon energy carrier for transport applications where battery-electric systems face limitations, particularly in long-range and heavy-duty vehicles. However, hydrogen storage still remains a major engineering challenge due to trade-offs between mass, volume, energy consumption, safety, and cost.

This project evaluates leading hydrogen storage technologies at the systems level in order to determine how suitable they are for different transport applications.

## Research question

*Which hydrogen storage technology is most suitable for future transport applications?*

The answer depends on the application. This project models each technology at the system level (not just the material level) and applies multi-criteria decision analysis to give a quantitative answer for each use case.

## Scope

The assessment addresses three interlocking dimensions:

- **Materials** - properties, capacities, and limitations of representative storage media
- **Thermodynamics** - compression work, liquefaction penalties, and hydride desorption requirements
- **System design** - tank construction, thermal management, and fuel-cell drivetrain integration
- **Safety and practicality** - operating conditions, infrastructure requirements, and engineering constraints

## Technologies compared

| Technology | Representative system |
|---|---|
| Compressed hydrogen | Type IV composite tank, 700 bar |
| Liquid hydrogen | Cryogenic tank at 20 K with vacuum-insulated walls |
| Metal hydride | TiFe (low-temperature) and MgH₂ (high-capacity) systems |

## Applications considered

- **Fuel-cell passenger car** - ~5 kg H₂, 500 km range, ≤5 min refuel, tight mass/volume envelope
- **Heavy-goods truck** — 40–80 kg H₂, longer refuel windows acceptable, cost-sensitive

## Methodology

1. **System-level modelling** of each technology and application, calculating:
   - Gravimetric density (kg H₂ / kg system)
   - Volumetric density (kg H₂ / L system)
   - Well-to-tank energy efficiency
   - Refuel time
   - Estimated system cost per kg H₂ stored
2. **Multi-criteria decision analysis (MCDA)** with application-specific weightings
3. **Sensitivity analysis** on the dominant parameters

## Expected outcomes

This project aims to:

- Quantify the performance trade-offs between major hydrogen storage technologies
- Identify which technologies are best suited to passenger and heavy-duty transport
- Demonstrate how thermodynamics, materials selection, and system design influence engineering decisions
- Develop a transparent framework for comparing future hydrogen storage solutions

## Repository structure

```
├── data/           Input data (material properties, DOE targets, application specs)
├── src/            Python modules for each technology and shared calculations
├── notebooks/      Jupyter notebooks running the analysis and generating figures
├── results/        Output figures and tables
├── report/         Final written report
└── docs/           Assumptions and methodology documentation
```

## Reproducing the analysis

```bash
git clone https://github.com/YOUR-USERNAME/hydrogen-storage-transport-comparison.git
cd hydrogen-storage-transport-comparison
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in numerical order.

## Progress

- [ ] Compressed hydrogen system model
- [ ] Liquid hydrogen system model
- [ ] Metal hydride system model
- [ ] Multi-criteria decision analysis
- [ ] Sensitivity analysis
- [ ] Final report

## Skills Demonstrated

- Thermodynamic analysis
- Materials selection
- Engineering economics
- Multi-criteria decision analysis
- Python data analysis
- Technical report writing

## References

Key sources will be listed in `docs/assumptions.md` as the project develops.

## Author

Ellie Tsolakos - Natural Sciences Undergraduate