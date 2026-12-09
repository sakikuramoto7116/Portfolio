---
layout: project
title: Bridge/Truss Problem
description: Develop a suitable truss design for the Ithaca community
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/Sydney_Harbour_Bridge-16_October_2025.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---
## Summary
For my ENGRD 2020 Final Project, I was tasked with designing a lightweight pedestrian bridge across a narrow gorge in Ithaca, NY.
The main objectives were to design a bridge that meets the factor of safety and minimizes the total weight of the bridge while still meeting all of the requirements. A Pratt truss configuration was chosen for its efficient distribution of tensile and compressive forces.

## Design Objectives and Requirements

| Parameter | Design Requirement |
| --- | --- |
| Bridge span | 12 m |
| Truss height | 2–3 m |
| Bridge width | 2 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

## 1. Initial Sketches and Geometry
### 1.1 Initial Design Sketches
![Initial sketches]({{ "/assets/images/initial-sketches.jpg" | relative_url }})

### 1.2 Selected Truss Geometry
The bridge has a Pratt truss configuration, made up of six panels that are 2m long. The bridge height is 2.5m. A pin support is located at point A and a roller support at point L.
![Pratt truss geometry]({{ "/assets/images/pratt-truss.jpg" | relative_url }})

## 2 Free Body Diagrams and Support Reactions
### 2.1 Loading Conditions
Since the bridge has two symmetrical longitudinal trusses, the total pedestrian load (30kN) is distributed equally between them. Loading conditions and support reactions were determined using equilibrium analysis. 
![FBD Work]({{ "/assets/images/work-1.jpg" | relative_url }})
![FBD Truss]({{ "/assets/images/FBD-truss.jpg" | relative_url }})

## 3. Member-Force Analysis
### 3.1 Method of Joints

![Joints]({{ "/assets/images/work-2.jpg" | relative_url }})

### 3.2 Initial Member-Force Results

| Members | Force (kN) | Behavior |
| --- | ---: | --- |
| AB, JL | -8.004 | Compression |
| AC, KL | 5.000 | Tension |
| BC, JK | 2.500 | Tension |
| BD, HJ | -8.000 | Compression |
| BE, IJ | 4.802 | Tension |
| CE, IK | 5.000 | Tension |
| DE, HI | -1.250 | Compression |
| DF, FH | -9.000 | Compression |
| DG, GH | 1.601 | Tension |
| EG, GI | 8.000 | Tension |
| FG | 0.000 | Zero-force member |

The bottom members and interior diagonals experience tension, while the top members and inclined members experience compression. The largest compressive forces are in members DH and FH, at 9.0 kN. The largest tensile forces are in members EG and GI, at 8.0 kN. Based on these results, larger cross sections for the main compression members are needed to reduce the risk of buckling. The remaining members would have a smaller cross-section to minimize structural weight.

## 4. Material and Cross-Section Selection
### 4.1 Material choice
![Material Properties]({{ "/assets/images/properties.png" | relative_url }})
Five potential materials were considered for the proposed truss based on the material properties table provided by ENGRD 2020. Materials were compared based on density, yield strength, and Young's modulus. Although aluminum has the lowest density, it has relatively low yield strength. Brass and bronze have higher densities, which is not ideal for lightweight design. From the cost perspective, although titanium offers high strength with low density, it is more expensive. 

Among these materials, structural steel was selected because it had the highest Young's modulus and sufficient yield strength. 

### 4.2 ross-Section Selection
Square hollow cross sections were selected as they distribute material away from the centroid. Using the results from the initial member-force analysis, larger cross sections were assigned to the top members and inclined end members as they experience high compressive forces. 
![Cross section]({{ "/assets/images/cross-section.png" | relative_url }})

![work3]({{ "/assets/images/work3.png" | relative_url }})

| Member Group | Members | Cross Section (mm) | Area (mm²) |
| --- | --- | --- | ---: |
| Inclined end members | AB, JL | 40 × 40 × 3 | 444 |
| Top members | BD, DF, FH, HJ | 40 × 40 × 3 | 444 |
| Bottom members | AC, CE, EG, GI, IK, KL | 25 × 25 × 3 | 264 |
| Vertical members | BC, DE, FG, HI, JK | 25 × 25 × 3 | 264 |
| Interior diagonals | BE, DG, GH, IJ | 25 × 25 × 3 | 264 |

## 5. Structural Mass and Weight
### 5.1 Bridge Weight 
Mass of the members were calculated using cross sectional area, length, and the density of the structural steel given in the material properties table. 

![weight]({{ "/assets/images/weight.png" | relative_url }})

| Member Group | Quantity | Length (m) | Mass per Member (kg) | Total Mass (kg) |
| --- | ---: | ---: | ---: | ---: |
| Bottom chords | 6 | 2.000 | 4.150 | 24.900 |
| Top chords | 4 | 2.000 | 6.980 | 27.919 |
| Inclined end posts | 2 | 3.202 | 11.173 | 22.346 |
| Vertical members | 5 | 2.500 | 5.188 | 25.938 |
| Interior diagonals | 4 | 3.202 | 6.643 | 26.573 |
| **Total per truss** | **21** | — | — | **127.677** |
| **Total for both trusses** | **42** | — | — | **255.35** |

Since the bridge has two identical longitudinal trusses, the combined structural mass is 255.35 kg. 

### 5.2 Design Iterations

Initially, the bridge design had identical cross sections throughout the truss for overall simplicity. If members were assigned to 40 x 40 x 3 mm square hollow cross sections, the combined mass of the two trusses would be approximately 360.91 kg. Taking into account the need to reduce structural weight and the larger cross sections needed for members more likely to be susceptible to buckling, I decided to have two different cross sections. Having some members as 40 x 40 x 3mm and 25 x 25 x 3mm, the total mass was reduced to 255.25kg. This is a mass reduction of around 29.3% while still satisfying the bridge structural requirements.

### 5.3 Pedestrian Weight and Truss Design
Since the initial member-force analysis above only accounted for pedestrian loading and not the weight of the self-weight, an updated force analysis was conducted.  

![calc]({{ "/assets/images/updated-calc.png" | relative_url }})

| Joints | Pedestrian Load (kN) | Self-Weight (kN) | Total Load (kN) |
| --- | ---: | ---: | ---: |
| A, L | 1.250 | 0.0752 | 1.3252 |
| B, J | 0.000 | 0.1471 | 0.1471 |
| C, K | 2.500 | 0.0662 | 2.5662 |
| D, H | 0.000 | 0.1265 | 0.1265 |
| E, I | 2.500 | 0.0987 | 2.5987 |
| F | 0.000 | 0.0939 | 0.0939 |
| G | 2.500 | 0.1313 | 2.6313 |

![updated]({{ "/assets/images/updated.png" | relative_url }})

### 5.4 Updated Member-Force Analysis


![updated]({{ "/assets/images/update-joint.png" | relative_url }})

| Members | Initial Force (kN) | Final Force (kN) | Behavior |
| --- | ---: | ---: | --- |
| AB, JL | -8.004 | -8.710 | Compression |
| AC, KL | 5.000 | 5.441 | Tension |
| BC, JK | 2.500 | 2.566 | Tension |
| BD, HJ | -8.000 | -8.711 | Compression |
| BE, IJ | 4.802 | 5.235 | Tension |
| CE, IK | 5.000 | 5.441 | Tension |
| DE, HI | -1.250 | -1.489 | Compression |
| DF, FH | -9.000 | -9.801 | Compression |
| DG, GH | 1.601 | 1.745 | Tension |
| EG, GI | 8.000 | 8.711 | Tension |
| FG | 0.000 | -0.094 | Compression |

Including the self-weight of the members increased the magnitude of internal forces on the truss. Now, these values of the updated forces will be used to account for final stress, FOS, deflection, and buckling considerations. 

## 6. Stress Analysis, Factor of Safety, Deflection

### 6.1 Axial Stress Analysis

![FOS]({{ "/assets/images/FOS.png" | relative_url }})

| Members | Force (kN) | Area (mm²) | Stress Magnitude (MPa) | Yield FOS |
| --- | ---: | ---: | ---: | ---: |
| AB, JL | -8.710 | 444 | 19.62 | 12.74 |
| AC, KL | 5.441 | 264 | 20.61 | 12.13 |
| BC, JK | 2.566 | 264 | 9.72 | 25.72 |
| BD, HJ | -8.711 | 444 | 19.62 | 12.74 |
| BE, IJ | 5.235 | 264 | 19.83 | 12.61 |
| CE, IK | 5.441 | 264 | 20.61 | 12.13 |
| DE, HI | -1.489 | 264 | 5.64 | 44.32 |
| DF, FH | -9.801 | 444 | 22.07 | 11.33 |
| DG, GH | 1.745 | 264 | 6.61 | 37.82 |
| EG, GI | 8.711 | 264 | 33.00 | 7.58 |
| FG | -0.094 | 264 | 0.36 | 702.76 |

The minimum factor of safety against yielding is 7.58, which is above the requirement of 2. All members satisfy the specified factor of safety requirement. 

### 6.2 Buckling Analysis
Additional buckling analysis was performed on the truss's compressed members.

![buckle]({{ "/assets/images/buckling.jpg" | relative_url }})


| Compression Members | Buckling Load (kN) | Buckling FOS |
| --- | ---: | ---: |
| AB, JL | 19.638 | 2.25 |
| BD, HJ | 50.321 | 5.78 |
| DF, FH | 50.321 | 5.13 |
| DE, HI | 6.851 | 4.60 |
| FG | 6.851 | 72.95 |

The members have high factors of safety against yielding. However, the inclined members AB and JL are more susceptible to buckling. The minimum calculated factor of safety is 2.25, which is above the minimum of 2.0. 

### 6.3 Deflection Analysis

Lastly, I conducted a unit-load method to calculate the vertical deflection at the midpoint of the bridge. A virtual unit load of 1N was applied at joint G. 

![deflect]({{ "/assets/images/work4.jpg" | relative_url }})


| Members | Actual Force (kN) | Virtual Force Coefficient | Combined Contribution (mm) |
| --- | ---: | ---: | ---: |
| AB, JL | -8.710 | -0.6403 | 0.40214 |
| AC, KL | 5.441 | 0.4000 | 0.16488 |
| BC, JK | 2.566 | 0.0000 | 0.00000 |
| BD, HJ | -8.711 | -0.8000 | 0.31392 |
| BE, IJ | 5.235 | 0.6403 | 0.40650 |
| CE, IK | 5.441 | 0.4000 | 0.16488 |
| DE, HI | -1.489 | -0.5000 | 0.07051 |
| DF, FH | -9.801 | -1.2000 | 0.52980 |
| DG, GH | 1.745 | 0.6403 | 0.13550 |
| EG, GI | 8.711 | 0.8000 | 0.52795 |
| FG | -0.094 | 0.0000 | 0.00000 |
| **Total** | | | **2.71607** |

The calculated midpoint deflection is 2.716 mm, which is lower than the requirement of 25 mm. Hence, the selected material and the dimensions provide enough stability. 

## 7. Final Design

![final]({{ "/assets/images/FIN.png" | relative_url }})

### 7.1 Final Design Specifications

| Parameter | Requirement | Final Design |
| --- | --- | --- |
| Bridge span | 12 m | 12 m |
| Truss height | 2–3 m | 2.5 m |
| Bridge width | 2 m | 2 m |
| Pedestrian load | 30 kN | 30 kN |
| Minimum factor of safety | 2.0 | 2.25 |
| Maximum vertical deflection | 25 mm | 2.72 mm |
| Longitudinal truss mass | Minimize | 255.35 kg |
| Material | Appropriate selection | Structural steel |


## Conclusion

The final proposed bridge has two parallel Pratt trusses that are 12 meters long, 2.5 meters high, and 2 meters wide. Structural steel was chosen for its strength in yield and lower density. Two different square hollow sections were used to mitigate compressive forces on the top members of the truss. The design has a mass of 255.35 kg, minimum factor of safety of 2.25 mm, and maximum vertical deflection of 2.72 mm. 

Further improvements include evaluating alterantive materials with stronger yield strength, investigate joint strength, and other environmental loading conditions. 

All images were created in google slide: https://docs.google.com/presentation/d/1sxKW1El4lk1nFSYVGhOSvAc-Z1SsR01TKjW2zG6NJhU/edit?usp=sharing


