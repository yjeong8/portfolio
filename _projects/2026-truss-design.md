---
layout: project
title: Truss Design
description: Project for ENGRD 2020 Statics
  - ...
featured: true   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

For our ENGRD2020 Statics & Mechanics of Solids class, I was asked to design a suitable truss configuration for a pedestrian bridge over a narrow gorge in Ithaca. The design requirements were as follows: 
/assets/images/statics-design-requirement.png

First, I analyzed the forces in each member for two different truss designs, each with four horizontal bottom members. Since a bridge would have two trusses, each truss must support a 15kN distributed load. 
Option 1: 
/assets/images/statics-opt1.png

and Option 2:
/assets/images/statics-opt2.png

I added these values to a spreadsheet and calculated the total mass of each structure, using aluminum as the material. Values of density, yield strengths, Young's modulus, and shear modulus were taken from the Statics formula sheet.

/assets/images/statics-opt1-forces.png
/assets/images/statics-opt2-forces.png
/assets/images/statics-material-selector.png

Notes about spreadsheet calculations:

Positive forces means tension, negative forces means the member is in compression.

Required area was calculated by: A=|Force at yield stress/(yield strength/2)|
This is because stress=F/A --> A=F/stress. For stress, I used yield strength/2 because the Factor of Safety is 2.

Volume was calculated by: Length*Area
Mass was calculated by: Volume*Density, since density=m/v

The conclusion from these calculations was that total mass of the trusses would be exactly the same. However, the option 2 truss's maximum member force is lower than that of option 1. 

Next, I conducted a buckling analysis by calculating required I for each of the members in compression. I did this by using the equation
Pcr= (pi^2)EI/L^2. Rearranging the equation, I get I=Pcr*L^2/(pi^2 * EI). Taking the member force as Pcr and using E for steel, I get:
/assets/images/statics-buckling.png

Comparing these values of I against the values of rolled steel shapes (found in appendix of Statics textbook), these values were far smaller than that of any of the shapes in the textbook. This means buckling will likely not be the constraining factor in this truss design.

Next, I calculated the average area required and the total mass of both trusses based on the deflection limit of 25mm. I did this by using the unit load method:

/assets/images/statics-unit-opt1.jpg
/assets/images/statics-unit-opt2.jpg

I added this to the spreadsheet and calculated avg area required, and total mass required (using material properties of steel). 

/assets/images/statics-opt1-unit.png
/assets/images/statics-opt2-unit.png

Since deflection = sum(N*n*L/AE) but we assume A and E remain constant for all members, we can rearrange equation to get A=sum(N*n*L)/E*deflection. Total mass required is lower for the option 1, which requires 7874kg per truss, versus 8182kg per truss for option 2. Therefore, we go with option 1.

I decided to go with steel rather than aluminum because using aluminum would give an average area of around 65,000 mm^2, while with steel, the design requires an average area of 22,782 mm^2, at a similar mass. To minimize bulkiness of the bridge, I went with steel.

![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
