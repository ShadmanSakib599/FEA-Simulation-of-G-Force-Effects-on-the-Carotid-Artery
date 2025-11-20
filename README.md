# FEA Simulation of G-Force Effects on the Carotid Artery

**Please refer to the PDF report included in this repository for full details and methodology.**

## Project Overview  
This project presents a finite-element analysis (FEA) of how high G-forces affect the structural behaviour of the human carotid artery. The simulation captures deformation, stress distribution and potential failure or high-risk regions under dynamic loading scenarios corresponding to aviation, spaceflight or high-acceleration environments.

## Motivation  
In high-G environments (e.g., fighter jets, rapid manoeuvres, centrifuge training), blood flow and vessel mechanics in the neck region may undergo acute stress. Understanding how the Carotid Artery responds to those loads is critical for safety, biomedical device design and physiological research.

## Key Objectives  
- Model the carotid artery geometry (simplified/idealised) and its material properties under realistic assumptions.  
- Apply G-force loading conditions (axial, radial or mixed) to the vessel wall via FEA.  
- Evaluate deformation, maximum principal stress, von Mises stress and risk-zones under various G-levels.  
- Provide insight into possible mechanical failure or biomechanical risk in high-acceleration conditions.

## Repository Contents  
| File Name                                   | Type       | Description |
|---------------------------------------------|------------|-------------|
| `CarotidArtery_GForce_FEA_Model.step`       | STEP       | CAD model of the carotid artery geometry used in the study. |
| `FEA_Setup_GForce_Loads.inp`                | ABAQUS/FEA | Input file (or script) defining loading, boundary conditions and solver settings. |
| `Results_vonMises_XXG.png`                  | Image      | Example output showing von Mises stress contour under given G-load. |
| `Results_Deflection_XXG.png`                | Image      | Example output of deformed shape of artery under load. |
| `Report_FEA_GForce_Carotid.pdf`             | PDF        | Full documentation of assumptions, mesh convergence, results and discussion. |

*(Adjust filenames to match your actual files if needed.)*

## Methodology  
1. **Geometric modelling** – A simplified carotid artery segment was modelled with appropriate dimensions (length, wall thickness, curvature) based on anatomical literature.  
2. **Material properties** – The vessel wall material properties (elastic modulus, Poisson’s ratio, possible anisotropy) were selected from published biomechanical data.  
3. **Mesh generation & verification** – A finite element mesh was generated, and a convergence study was performed to ensure accuracy of key stress/deformation metrics.  
4. **Loading conditions** – G-force loading scenarios (e.g., 5 G, 10 G, 15 G) were applied in relevant directions (axial or lateral) to the vessel model. Boundary conditions were set to reflect physiological constraints (e.g., fixed ends or anchored tissue supports).  
5. **Post-processing** – Results were analysed in terms of maximum stresses, deformations, and potential failure criteria (e.g., yield stress of vessel wall, fatigue risk). The results were compared across loading scenarios.

## Key Findings  
- Stress levels increased non-linearly with applied G-force, with critical stress thresholds approached at higher levels.  
- Deformations become significant beyond certain G values, suggesting risk of vessel compromise under extreme acceleration.  
- The analysis highlights specific regions (e.g., curvature, bifurcation zones) that are mechanically vulnerable under G-stress.

## Usage  
- To rerun or modify the simulation, open the FEA input file in your finite element solver (e.g., ABAQUS, ANSYS) and adjust loading magnitude, direction or mesh density.  
- Use the STEP file to modify the geometry or integrate with other anatomical models.  
- The results in the repository serve as a reference for comparing your modified boundary or loading conditions.

## Relevance & Applications  
This simulation has direct relevance for:  
- Aerospace medicine and pilot safety during high-G manoeuvres.  
- Biomedical device development (e.g., neck protection systems, hemodynamic monitoring under high acceleration).  
- Research into vascular mechanics and failure under extreme mechanical environments.  
- Educational demonstrations of how FEA can be applied to biomechanics and physiological structures.

---
