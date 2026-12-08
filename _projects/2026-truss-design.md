---
layout: project
title: Truss Design
description: Project for ENGRD 2020 Statics
featured: true   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

For our ENGRD2020 Statics & Mechanics of Solids class, I was asked to design a suitable truss configuration for a pedestrian bridge over a narrow gorge in Ithaca. The design requirements were as follows: 
![design requirements]({{ "/assets/images/statics-design-requirement.png" | relative_url }})

First, I analyzed the forces in each member for two different truss designs, each with four horizontal bottom members. Since a bridge would have two trusses, each truss must support a 15kN distributed load. 
Option 1: 
![opt1]({{ "/assets/images/statics-opt1.png" | relative_url }})


and Option 2:
![opt2]({{ "/assets/images/statics-opt2.png" | relative_url }})


I added these values to a spreadsheet and calculated the total mass of each structure, using aluminum as the material. Values of density, yield strengths, Young's modulus, and shear modulus were taken from the Statics formula sheet.

![forces1]({{ "/assets/images/statics-opt1-forces.png" | relative_url }})

![forces2]({{ "/assets/images/statics-opt2-forces.png" | relative_url }})

![materials]({{ "/assets/images/statics-material-selector.png" | relative_url }})

Notes about spreadsheet calculations:

Positive forces means tension, negative forces means the member is in compression.

Required area was calculated by: A=|Force at yield stress/(yield strength/2)|
This is because stress=F/A --> A=F/stress. For stress, I used yield strength/2 because the Factor of Safety is 2.

Volume was calculated by: Length*Area

Mass was calculated by: Volume*Density, since density=m/v

The conclusion from these calculations was that total mass of the trusses would be exactly the same. However, the option 2 truss's maximum member force is lower than that of option 1. 

Next, I conducted a buckling analysis by calculating required I for each of the members in compression. I did this by using the equation
Pcr= (pi^2)EI/L^2. Rearranging the equation, I get I=Pcr*L^2/(pi^2 * EI). Taking the member force as Pcr and using E for steel, I get:
![buckless]({{ "/assets/images/statics-buckling.png" | relative_url }})


Comparing these values of I against the values of rolled steel shapes (found in appendix of Statics textbook), these values were far smaller than that of any of the shapes in the textbook. This means buckling will likely not be the constraining factor in this truss design.

Next, I calculated the average area required and the total mass of both trusses based on the deflection limit of 25mm. I did this by using the unit load method:
![design requirements]({{ "/assets/images/statics-unit-opt1.jpg" | relative_url }})

![design requirements]({{ "/assets/images/statics-unit-opt2.jpg" | relative_url }})


I added this to the spreadsheet and calculated avg area required, and total mass required (using material properties of steel). 
![design requirements]({{ "/assets/images/statics-opt1-unit.png" | relative_url }})

![design requirements]({{ "/assets/images/statics-opt2-unit.png" | relative_url }})

Since deflection = sum(N\*n\*L/AE) but we assume A and E remain constant for all members, we can rearrange equation to get A=sum(N\*n\*L)/E*deflection. Total mass required is lower for the option 1, which requires 7874kg per truss, versus 8182kg per truss for option 2. Therefore, we go with option 1.

I decided to go with steel rather than aluminum because using aluminum would give an average area of around 65,000 mm^2, while with steel, the design requires an average area of 22,782 mm^2, at a similar mass. To minimize bulkiness of the bridge, I went with steel.



