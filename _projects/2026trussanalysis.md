---
layout: project
title: Truss Analysis
description: Class project 
technologies:
  - Method of Joints
  - Failure Analysis
featured: false   # change to true to always show this project on your home page
image: /assets/images/statics_pic1.png
imagealt: Free Body Diagram for Warren Truss Analysis
---

> 📄 

As part of a project for my Statics & Mechanics of Materials class, I was tasked with designing a truss-based pedestrian bridge for the Ithaca Community. It had to meet the following criteria:

![Requirements]({{ "/assets/images/statics-reqs.png" | relative_url }})


Additionally, the guiding goal was saving on cost by using members efficiently and picking material wisely. 

I started with an inital sketch of what I was asked, along with some quick calculations and labeled forces. 

![Initial sketches]({{ "/assets/images/statics-pic2.png" | relative_url }})


Then, I read on the most common types of trusses for pedestrian bridges, which seemed to be Warren Trusses and Pratt Trusses. 

I created FBDs for these forms and confirmed their rigidity with the condition m+3=2j

![Rigidity condition]({{ "/assets/images/statics-pic3.png" | relative_url }})

To begin member force analysis, I started with an estimate accounting for the pedestrian load only. While I will ultimately need to account for the weight of the truss in my final design, starting with these rough calculations will give me baseline forces on which I can build when I pick a material. 

I performed a method of joints on both trusses to solve for their members values and sense, meaning tension or compression. To account for the distributed load, I mapped the load as equivalent nodal loads, which also gave me known values to help in my joint analysis.  

![Derivation of equivalent nodes on a Warren Truss]({{ "/assets/images/statics-pic4.png" | relative_url }})

![Derivation of equivalent nodes on a Pratt Truss]({{ "/assets/images/statics-pic5.png" | relative_url }})

Becuase of symmetry, I could perform the method of joints for only the left side of each truss, then use those for the right side as well. 

![Warren Truss Method of joints and example calculation]({{ "/assets/images/statics-pic6.png" | relative_url }})

After performing the method of joints across both trusses, these were my resuling values:

![Warren Truss preliminary Method of joints results]({{ "/assets/images/statics-pic7.png" | relative_url }})

![Pratt Truss preliminary Method of joints results]({{ "/assets/images/statics-pic8.png" | relative_url }})

With these placeholder values established and knowledge of what I could expect for my maximum stresses in tension and compression, I moved on to material analysis. 

Choosing a material:
Considerations: Cost; Availability (very rare, can't be formed into certain cross sections, etc.); Safety (yielding combined with above geometries will meet minimum factor of safety);Appropriate for Ithaca weather (very cold, frequent use of road salt)

Initial google searches have directed toward steel for weather protection and longevity, especially in harsh conditions; Leading options are ASTM A500 steel and EN S355 steel

EN S355 (= S335J2H hot finished for hollow circle cross section): tensile strength = 470 MPA, yield strength = 355 Mpa
ASTM A500 (grade b): tensile strength = ~400 Mpa, yield strength = ~317 Mpa
	EN S355 offers a higher tensile strength and higher yield strength than ASTM A500 
	EN S355 is required to endure impact toughness for extremely cold temperatures (-20 deg C), but ASTM A500 is not required to experience this testing.
	They have near identical weights 

Cost considerations:
	EN S355 ->  ~0.90 Britsh pounds per kg -> ~ $1.17 / kg 
		European-regulated -> would also encounter high tariffs on top of the cost being almost double the price of ASTM A500
	ASTM A500 -> ~$0.50 / kg 
	
Despite the strength advantages to EN S355, the cost being over double doesn't outweigh the marginal strength benefits, especially for a truss that does not need to support giant loads. 
	

Choosing cross-section geometry:
	In an ideal pin-jointed truss, members only carry axial forces, so we can neglect bending in the analysis.
		For same weight and length, a hollow circular cross section resists buckling better than a solid circular cross section
		Hollow circular cross section also saves on weight of material
	Impact on resisting deflection: 
		Delta = PL/EA -> for same material, length, and applied force, if the areas are the same, they resist deflection equally. 
		If we were restrained by a max outer radius, the hollow cross section would have a smaller A value, INCREASING the deflection (not good)
			However, we are not constrained by this inherently, and given how the hollow circle can significantly increase the moment of inertia (because raised to fourth power), it seems that the hollow circular cross section is the better choice. 

Based on this analysis, I am going to choose ASTM A500 steel and a hollow circular cross section. I am also going to pick two different cross section diameters for the members in tension versus compression; members in tensions do not experience buckling like members in compression, in which having slightly more material can impact their shape/pattern of buckling. In tension, we can afford a narrower cross section because we don't need this allowance to buckle. 

Below are my calculations to determine the cross sectional area and moment of interia from chosen values for the inner and outer diameters. These were selected arbitrarily and I will confirm later that they appropriately meet the factor of safety.

![Area and moment of inertia calculations]({{ "/assets/images/statics-pic9.png" | relative_url }})

I used the area to calculate the weight of each type of truss, based on the mass, density, and length of members. Knowing this weight will help check the preliminary method of joints.

![Weight calculations for Warren and Pratt Trusses]({{ "/assets/images/statics-pic10.png" | relative_url }})

Now accounting for the weight in the free body diagrams for both trusses, we get reactions of Ay = By = 8.383 kN in the Warren truss and Ay = By = 8.411 kN in the Pratt Truss. 

![New reactions]({{ "/assets/images/statics-pic11.png" | relative_url }})

This enabled me to recalculate the method of joints and find the true force and sense along each member: 

![Warren Joint Analysis, including truss weight]({{ "/assets/images/statics-war-new.png" | relative_url }})
![Pratt Joint Analysis, including truss weight]({{ "/assets/images/statics-pratt-new.png" | relative_url }})

An important note is that the inclusion of the truss weight changed V3 in the Pratt truss from a zero force member to one in light compression. 

The maximum tension and compression values highlighted in each image will be used to calculate the yielding factor of safety and buckling factor of safety, respectively. This is because tension dictates now much something can be pulled axially, and compression dictates the forth it can stand when pushed down.

The orange values on the Pratt table are included because the Pratt truss's lengths are not uniform, so we must also calculate the compression buckling with values at both lengths.

We are required to maintain a factor of safety of 2, so that remains the benchmark in every calculation.

![Yielding factor of safety]({{ "/assets/images/statics-pic12.png" | relative_url }})

![Buckling factor of safety, Warren Truss]({{ "/assets/images/statics-pic13.png" | relative_url }})

![Buckling factor of safety, Pratt Truss]({{ "/assets/images/statics-pic14.png" | relative_url }})

All scenarios meet the required factor of safety, showing that the selected values for the diameters and lengths were appropriate. 

Now, we must consider the vertical deflection, which cannot exceed 25mm. I used the unit load equation for a pin-jointed truss:

![Unit load equation]({{ "/assets/images/statics-pic15.png" | relative_url }})

Use this formula to confirm if the vertical deflection in each truss is under the limit.

![Vertical deflection calculations]({{ "/assets/images/statics-pic16.png" | relative_url }})

Lastly, we must determine the total structural mass of each truss. Because I started by splitting the applied load, we must multiply our previously calculated values to find the weights of both halves of the trusses. 

![Total Structural Mass]({{ "/assets/images/statics-pic17.png" | relative_url }})


Both structures meet all the criteria. Therefore, the final decision can be made based on cost, the motivating factor from the start. Because the Warren Truss requires slightly less material than the Pratt truss, it will be less expensive. Costs for just the truss members -- not baseboards, pins, etc. -- can be determined using the previously shown price per kilogram. 

At w_total = 360.10 kg and price of $1.17/kg, the total cost for truss materials in the Warren truss would be about $421.32. 

Final Design Reccomendations:
Utilize the versatility and simplicity of the Warren truss for this project, and combine it with the hollow circular cross section that will do the most to prevent buckling. While the Pratt truss is very nearly simliar, our mission to minimize cost helps direct us to the Warren truss.

![Final Design Drawing]({{ "/assets/images/statics-picfin.png" | relative_url }})


Sources (for material and cross section decision):
https://theolternative.com/guides/steel-grade-equivalents/ 
https://theolternative.com/guides/steel-grade-equivalents/ 
(https://www.ruchenggroup.com/what-is-s355-steel-properties-grades-and-common-uses-explained)
https://www.lgpipeindia.com/astm-a500-grade-b-pipe.html#price


