# Pool-Boiling-of-Novec-7000-using-Euclidian-RPI-model-and-0-D-framework
Comparative 0-D (MATLAB XBOIL + CoolProp) and 2D CFD (ANSYS Fluent RPI/VOF + C UDFs) study of Novec 7000 pool boiling on plain vs. microchanneled copper surfaces.

---

## Project Overview

Highly wetting dielectric fluids like Novec 7000 exhibit very low surface tension (12.4 mN/m), which aggressively floods surface cavities and causes default water-based CFD boiling correlations (such as Lemmert–Chawla) to severely over-predict nucleation site density. 

To address this, this repository implements a two-stage workflow:
1. **0-D Analytical Pre-Screening (MATLAB + XBOIL + CoolProp):** Evaluates Heat Flux Partitioning (HFP) sub-models in milliseconds against experimental plain-copper baselines to eliminate compensatory errors before running CFD.
2. **2D Multiphase CFD (ANSYS Fluent + C UDFs):** Applies the tuned correlations via custom `DEFINE_BOILING_PROPERTY` UDFs in an Eulerian RPI wall-boiling model, alongside direct interface-tracking Volume of Fluid (VOF) simulations, to benchmark plain vs. 0.5 mm microchanneled geometries.

---

## Working Fluid Properties (Novec 7000 at 1 atm)

Properties sourced from the 3M™ Novec™ 7000 Safety Data Sheet and CoolProp (`HFE7000`):

| Property | Symbol | Value |
| :--- | :---: | :--- |
| Saturation Temperature | $T_{\text{sat}}$ | $34\,^\circ\text{C}$ |
| Liquid Density | $\rho_l$ | $1400\text{–}1410\text{ kg/m}^3$ |
| Vapor Density (Ideal Gas Approx.) | $\rho_v$ | $\approx 7.93\text{ kg/m}^3$ |
| Latent Heat of Vaporization | $h_{lv}$ | $142\text{ kJ/kg}$ |
| Surface Tension | $\sigma$ | $12.4\text{ mN/m}$ |
| Liquid Specific Heat | $C_{p,l}$ | $1300\text{ J/(kg}\cdot\text{K)}$ |
| Liquid Thermal Conductivity | $k_l$ | $0.075\text{ W/(m}\cdot\text{K)}$ |
| Liquid Dynamic Viscosity | $\mu_l$ | $0.00047\text{ Pa}\cdot\text{s}$ |
| Molar Mass | $M$ | $200\text{ g/mol}$ |

---

## Methodology

### 1. 0-D Heat Flux Partitioning Pre-Screening (`01_matlab_0D_xboil/`)
* Built on the open-source **XBOIL** framework (Colombo & Bidar) coupled with **CoolProp** (`config.fluid = "HFE7000"`).
* Partitions total wall heat flux into evaporation ($q''_{\text{evap}}$), quenching ($q''_{\text{quench}}$), and single-phase convection ($q''_{\text{conv}}$) over a wall superheat sweep ($\Delta T_w = 1\text{–}30\text{ K}$).
* Screens bubble departure diameter ($D_d$), departure frequency ($f$), and nucleation site density ($N_b$) sub-models to match experimental Novec 7000 plain-copper data.

### 2. Computational Domain & Boundary Conditions (`03_cfd_setup/`)
* **Flat Surface Baseline:** Sized using the Rayleigh–Taylor instability wavelength ($L_{\text{cap}} \approx 0.95\text{ mm}$, $\lambda_c \approx 6.0\text{ mm}$, $\lambda_D \approx 10.4\text{ mm}$) to allow natural vapor column development. Simulated on a **14 mm × 10 mm** domain (or $\lambda_D / 2$ with symmetry) using translational periodic side boundaries.
* **Microchanneled Surface:** Models **0.5 mm** microchannels with an **8 mm** pressure outlet height, leveraging single-channel periodic boundaries (0.5 mm width) or half-channel symmetry (0.25 mm width) to minimize computational cost.

### 3. Meshing & Solver Strategy
* **Mesh:** Mapped quadrilateral face meshing (**50 µm** bulk element size) for high orthogonal quality and minimal interface smearing.
* **Boundary Layer:** 15–20 inflation layers along the heated wall with a **2–5 µm** first-layer thickness and a **1.1–1.15** growth rate to resolve the thermal boundary layer.
* **Multiphase Models:**
  * *Eulerian RPI Wall Boiling:* Hooks MATLAB-screened sub-models into ANSYS Fluent using compiled C UDFs (`DEFINE_BOILING_PROPERTY`).
  * *Volume of Fluid (VOF):* Directly resolves bubble nucleation, growth, departure, and liquid rewetting with CFL-controlled adaptive time stepping (Global Courant Number < 0.25).

---

## Validation Benchmarks

* **Experimental Baseline:** Plain copper Novec 7000 boiling curve (Mertens et al.).
* **Single-Bubble & Nucleate Boiling Correlations:** Fritz correlation (departure diameter), Zuber/Cole (departure frequency), and Rohsenow correlation (HTC).
* **Hydrodynamic CHF Limit (Zuber):**

```math
q''_{\text{CHF}} = 0.131 \, \rho_v^{1/2} h_{lv} \left[ \sigma g (\rho_l - \rho_v) \right]^{1/4}
```
---



## Tools & Requirements
* **ANSYS Fluent** (Eulerian Multiphase RPI & VOF solvers, C compiler for UDFs)
* **MATLAB** with **XBOIL** framework
* **CoolProp** (MATLAB wrapper configured for `HFE7000`)

---

## Author
**Tanay Dinesh Chouksey**  
B.Tech, Mechanical Engineering — IIT (BHU) Varanasi  
[GitHub](https://github.com/Tanay-Chouksey) • [LinkedIn](https://www.linkedin.com)
