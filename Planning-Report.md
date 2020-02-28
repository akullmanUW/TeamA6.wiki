# Abstract

We are tasked with designing and optimizing a plant for the production of 3-chloro-1-propene (allyl chloride) through the thermal chlorination of propylene at high temperature and moderate pressure in a fluidized bed reactor. The reactions involved are as follws: <br>
![](https://github.com/akullmanUW/TeamA6/blob/master/Abstract_Reactions.PNG) <br>
The targeted plant production is 20,000 metric ton per year and the product specifications are as follows: <br>
![](https://github.com/akullmanUW/TeamA6/blob/master/Abstract_Product_Specs.PNG) <br>
The plant will be comprised of three major sections: the reactor section, the separation section and several refrigeration sections. The reactor section includeds feed heating preparation, the fluidized bed reactor, a cooling cycle for the reactor and cooling preparation for separation. The separation section includes towers that each separates propylene(recycled), hydrogen chloride, chloropropene by-products, mixed chlorides by-products, and allyl chloride, each complete with reflux drums, reflux pumps and reboilers. Most of these towers need to operate at low temperatures and thsu require a refrigeration cycle using propylene. <br>
There exists myriad economic options in products and heat exchangers - only the main product specification is mandatory, and the other product specifications only need to be met when we wish to "sell" them and recover some costs, we can alternatively pay to dispose of them in which case there are no specifications. Since there exist high temperature streams in the process it'll also be possible to generate steam to use elsewhere. 
# Block-flow Diagram

![BFD](https://user-images.githubusercontent.com/59639743/75369159-bd63ac80-5877-11ea-94cb-1c0fc27b3c8f.JPG)
![BFD_Streams](https://user-images.githubusercontent.com/59639743/75369181-c8b6d800-5877-11ea-8c31-330cd76354a2.JPG)


# Initial Kinetics Data
The first image in the abstract is a screenshot from project 1 detailing the main and side reactions present in this process. Additionally, the enthalpy of the reaction is included. It should be noted that all of these values are negative. 

Side reactions:

![](https://github.com/akullmanUW/TeamA6/blob/master/thermodata1.png)

Primary reaction:

![](https://github.com/akullmanUW/TeamA6/blob/master/thermodata2.png)

Where the units of the activation energy are kJ/kmol, the units of pressure are kPa, and the temperature is in Kelvin

# Thermodynamics Package
Our group has decided to use the SRK method. This method is an incredibly common for mixtures with super critical components and hydrocarbons. The only time that this method shouldn't be used is when HCl is formed. The chlorine halogen can be dangerous and difficult to work with so it will be a point of focus during our analysis. This decision was ultimately motivated by ASPEN's method assistant tool. SRK is also recommended by the allyl chloride patent literature 

# Order of Magnitude Cost Estimate
From Turton Table 8.4, Prices of the product and feed are: Allyl Chloride $1.80/kg, Propylene $0.981/kg. <br>
20000 ton of allyl chloride sells for $3.6*10^7, that is, the annual revenue from the target production is $3.6*10^7/yr. <br>
Assuming an effective overall conversion of 80% of propylene and using the main target reaction given above, [20000/76.52/0.8*42.08](ton) = 13700 ton/yr of propylene must be  and that constitutes an annual raw material cost of roughly $1.34*10^7/yr. Hence the process is fundamentally profitable. 