# Intelligent Vehicle Monitoring

This repository brings together two independent projects for analyzing how fuel blends affect engine behavior. Each project is maintained in its own Git repository and included here as a submodule.

## Projects

| Project | Description | Repository |
| --- | --- | --- |
| Diesel–Iso-Butanol | PINN-based diesel and isobutanol engine analysis. | [cpstone2](https://github.com/Amiljason/cpstone2) |
| Petrol–Ethanol | Predicts ethanol blend percentages with physics-informed neural networks and estimates related engine impacts. | [cpstone](https://github.com/Amiljason/cpstone) |

Each project has its own source code, data, models, dependencies, and documentation. See its README for project-specific setup and usage instructions.

## Clone

Clone this repository with its submodules:

```bash
git clone --recurse-submodules https://github.com/Amiljason/finalCpst.git
cd finalCpst
