---
layout: project
title: Torque Wrench Design and Finite Element Analysis
description: Material selection, analytical modeling, and FEM analysis of a horizontally indicating torque wrench
technologies: [MATLAB, ANSYS, CAD, Granta EduPack, Material Selection]
image: /assets/images/wrench-final-cad.png
---

## Project Overview

The objective of this project was to design a horizontally indicating torque wrench rated for 600 in-lbf with a 3/8-inch drive. The distance from the drive center to the load point was fixed at 16 inches. The design required at least 1 inch of deflection, strength and crack growth safety factors of at least 2, and a fatigue safety factor of at least 1.5 at 100,000 fully reversed cycles.

---

## 5.1 The Baseline Design

### 5.1.1 Results

![Baseline CAD model](/fa25-portfolio-jackie-mon20/assets/images/wrench-baseline-cad.png)

The baseline M42 steel handle had a width of 0.45 in and a thickness of 0.50 in. I modeled it as a rectangular cantilever beam with a transverse load of 37.5 lbf.

| Quantity | Equation |
| --- | --- |
| Force | F = T/L |
| Moment of inertia | I = bh³/12 |
| Maximum bending stress | σ = 6T/(bh²) |
| Load point deflection | δ = 4TL²/(Ebh³) |
| Strength safety factor | S/σ |
| Crack growth safety factor | K_IC/(1.12σ√(πa)) |
| Fatigue safety factor | S_f/σ_a |

Here, h is the handle width, b is the thickness, T is the applied torque, and a is the assumed crack depth of 0.04 in.

| Hand calculation | Result | Requirement |
| --- | ---: | ---: |
| Maximum normal stress | 35.56 ksi | — |
| Load point deflection | 0.4214 in | ≥ 1 in |
| Strength safety factor | 10.40 | ≥ 2 |
| Crack growth safety factor | 1.06 | ≥ 2 |
| Fatigue safety factor | 4.22 | ≥ 1.5 |

![Baseline normal stress](/fa25-portfolio-jackie-mon20/assets/images/wrench-baseline-normal-stress.png)

![Baseline deformation](/fa25-portfolio-jackie-mon20/assets/images/wrench-baseline-deformation.png)

| FEM result | Value |
| --- | ---: |
| Maximum tensile normal stress | 79.835 ksi |
| Maximum total deformation at loaded end | 0.46389 in |

### 5.1.2 Questions

**How do the FEM and hand calculated maximum normal stresses compare?**

The FEM maximum tensile normal stress was approximately 124.5% higher than the hand calculation. The analytical model assumes a uniform cantilever beam, whereas the FEM model includes the drive geometry and localized stress concentrations near the drive.

**How do the FEM and hand calculated displacements compare?**

The FEM deformation was approximately 10.1% higher than the analytical prediction. This may be due to compliance of the drive and differences between the idealized beam support and the FEM boundary conditions. Both results were below the required 1 inch.

---

## 5.2 Your Design

### 5.2.1 Results

#### CAD Model and Design Iterations

![Improved CAD model](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-cad.png)

![Dimensioned CAD model](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-dimensions.png)

I first changed the material to D6AC steel while retaining the original geometry. This improved fracture resistance, but the deflection requirement was not met. I then reduced the handle width to 0.34 in and locally widened the head to accommodate the square drive.

| Dimension | Final design |
| --- | ---: |
| Drive center to load point | 16 in |
| Handle width | 0.34 in |
| Handle thickness | 0.50 in |
| Nominal square drive | 0.375 in |
| Head width | 0.540 in |
| Head length | 1.375 in |

#### Material Selection

I selected D6AC quenched and tempered low alloy steel because it offered higher fracture toughness than 300M high-carbon steel at a comparable material price. I used conservative strength and fracture property estimates and the upper bound of Young's modulus to estimate minimum deflection.

| Material property | Design input |
| --- | ---: |
| Young's modulus | 30.5 Mpsi |
| Poisson's ratio | 0.3275 |
| Strength input used in MATLAB | 220 ksi |
| Fracture toughness | 56.4 ksi√in |
| Fatigue strength at 100,000 cycles, R = −1 | 122 ksi |
| Density | 0.285 lb/in³ |
| Material price | $0.7915/lb |

| Analytical result | M42 baseline | D6AC original geometry | D6AC final geometry |
| --- | ---: | ---: | ---: |
| Deflection (in) | 0.4214 | 0.442 | 1.025 |
| Normal stress (ksi) | 35.56 | 35.56 | 62.28 |
| Strength SF (using supplied strength input) | 10.40 | 6.19 | 3.53 |
| Crack growth SF | 1.06 | 4.00 | 2.28 |
| Fatigue SF | 4.22 | 3.43 | 1.96 |

#### Loads and Boundary Conditions

![Loading and boundary conditions schematic](/fa25-portfolio-jackie-mon20/assets/images/wrench-boundary-conditions.svg)

The upper 0.40 in of the drive was constrained and a transverse force of 37.5 lbf was applied at the load point. The schematic represents the intended loading and constraints. Young's modulus and Poisson's ratio were used in the linear elastic ANSYS model.

#### FEM Normal Stress and Deformation

![Final normal stress contour](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-normal-stress.png)

![Final deformation contour](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-deformation.png)

| FEM result | Value |
| --- | ---: |
| Maximum tensile normal stress, initial contour | 59.933 ksi |
| Minimum compressive normal stress, initial contour | −65.384 ksi |
| Maximum absolute normal stress, initial contour | 65.384 ksi |
| Maximum normal stress along handle path | 58.689 ksi |
| Maximum tensile normal stress, finest mesh (not converged) | 244.41 ksi |
| Converged maximum total deformation at loaded end | 1.0389 in |

#### Mesh Convergence

![Deformation convergence](/fa25-portfolio-jackie-mon20/assets/images/wrench-deformation-convergence.png)

The deformation converged after one refinement, changing from 1.0365 to 1.0389 in. The reported change of 0.23211% was below the 5% allowable change. The converged deformation exceeded the 1-inch target.

![Normal stress convergence](/fa25-portfolio-jackie-mon20/assets/images/wrench-stress-convergence.png)

The maximum normal stress did not converge, increasing from 96.350 ksi to 244.41 ksi across four solutions. The last reported change was 28.729%. This suggests a possible stress singularity near the drive or idealized constraint, but this explanation has not been verified.

![Handle normal stress path](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-stress-path.png)

The maximum normal stress along the handle path was 58.689 ksi, approximately 5.8% below the analytical prediction. This supports the beam approximation away from the drive but does not establish global stress convergence.

| Criterion | Analytical estimate | Initial FEM normal-stress estimate | Required |
| --- | ---: | ---: | ---: |
| Deflection (in) | 1.025 | 1.0389 (converged) | ≥ 1 |
| Strength SF | 3.53 | 3.36 | ≥ 2 |
| Crack growth SF | 2.28 | 2.17 | ≥ 2 |
| Fatigue SF | 1.96 | 1.87 | ≥ 1.5 |

![Final equivalent stress](/fa25-portfolio-jackie-mon20/assets/images/wrench-final-equivalent-stress.png)

The equivalent stress contour shows a localized peak of 167.81 ksi near the drive. The simplified normal-stress safety factors are preliminary; the nonconverged global stress and multiaxial loading prevent verification of the complete wrench. The 220 ksi strength input must also be confirmed as yield strength before claiming compliance with the yield requirement.

#### Environmental and Economic Factors

| Property | Final design |
| --- | --- |
| Weight | 0.8832 lb |
| Estimated raw material cost | $0.70 |
| Recyclability | Yes |
| Machinability | Average |
| Fresh water corrosion resistance | Acceptable |

The raw material cost was estimated using the midpoint of the $0.662–$0.921/lb price range. Manufacturing, heat treatment, coating and shipping are not included.

---

## 5.2.2 Reflection

Other environmental factors to consider include the potential toxicity of corrosion-resistant coatings, recyclability, and the packaging and shipping footprint. Economic factors include production and machining costs and tool life. For safety, a maximum torque marking and a slip-resistant grip would help. Making the grip comfortable and the appearance polished could also improve customer satisfaction.

Additional information I would need includes shipping and manufacturing costs, the sequence of manufacturing and heat treatment, and tolerances. I would also need to understand the safety guidelines and testing requirements for selling this type of product.

To acquire this information, I would consult engineering handbooks and standards for heat treatment and machining. I would also talk to machinists, engineers working on similar products, and suppliers. Visiting a machine shop that works with the same material or manufactures similar tools would help me understand the process.

I think lifelong learning is essential for engineers because technology, materials, standards and regulations are constantly changing. New projects also require learning new things. Engineering failures can cause harm to others, so continuing to learn is important for keeping people safe. I envision myself staying up to date on new advances, taking time to learn unfamiliar topics, and learning from failures.
