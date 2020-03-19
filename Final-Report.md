# Response Memorandum

TO: Chad Curtis, VP Engineering <br>
<p>FROM: John Lu, Andrew Kullman, & Tommy Yoo, Junior Process Engineers <br>
<p>RE: Allyl Chloride Facility <br>
<p>DATE: March 19th, 2020 <br>
<p>COPIES: Griffin Ruehl, Senior Process Engineer <br>
Jack Rumpt, Senior Process Engineer <br>
<p>ATTACHMENTS: Report “Design and Optimization of a New 20,000-Metric-Tons-per-Year Facility to Produce Allyl Chloride at La Nueva Cantina, Mexico” <br>

In response to our assignment to design and optimize a new allyl chloride facility, attached is a report that details our study on the production of 20,000 ton per year of 99.9 wt% allyl chloride via the high-temperature chlorination of propylene. Based on the economic and operational constraints provided in the assignment, the process has a net present value (NPV) of $9,300,000, a discounted rate of return of 19.8% and a discounted payback period of 3.8 years. The fixed capital investment is estimated at $10,000,000 and the annual operating cost is $38,300,000/yr. A summary of all major pieces of equipment, operating costs, and other relevant economic and process information can be found in the report. 


# Title Page
### Appendix C. Project 2. Design and Optimization of a New 20,000-Metric-Tons-per-Year Facility to Produce Allyl Chloride at La Nueva Cantina, Mexico
### Prepared by: Andrew Kullman, John Lu, Tommy Yoo
Report compiled for CHEME 485 Process Design I Final Project

Due 3/19/2020

# Abstract

In response to the company's goal of expanding the allyl chloride production, we are tasked with designing and optimizing a new, 20,000-metric-ton-per-year allyl chloride production facility in La Nueva Cantina, Mexico. The facility uses the synthesis reaction of propylene and chlorine in a high temperature fluidized-bed reactor to produce allyl chloride and small amounts of other chloride by-products.
 
We referred to the company’s existing allyl chloride facility as a guideline in design and made minor changes to accommodate the new production objective and certain economic circumstances that differ from those revolving the design of the old plant, the raw material cost, for example. The simulation software Aspen was used to generate and/or verify decisions on adjustments to stream flow rates, equipment specifications, etc. Several iterations of simulations and optimization were performed on the process. Changes made to the existing design were mostly focused on equipment that involve large utility costs, such as high-power compressors and high-duty heat exchangers.

The final design of the facility’s fixed capital investment is approximated at $10,000,000, with an estimated yearly revenue of $42,100,000 and operating cost of $38,300,000. Using economic constraints provided by the assignment memo: 10% internal hurdle rate, 15% taxation rate, 2-year construction period, 15-year facility life and a 7-year MACRS depreciation schedule, the project’s net present value (NPV) is estimated to be $9,300,000, with a discounted rate of return at 19.8% and a payback period of 3.8 years. 



# Introduction

The assigned objective of this project is to design and optimize a new production facility that produces allyl chloride on a 20,000-metric-ton-per-year basis through the synthesis reaction between propylene and chlorine, as shown below: <br>
![](https://github.com/akullmanUW/TeamA6/blob/master/Abstract_Reactions.PNG) <br>

A process flow diagram of the company’s existing allyl chloride facility is provided, and any part of the process except the reactor unit was allowed to be altered with the purpose of maximizing the project's net present value (NPV). The original process from the existing plant is put into simulation using Aspen in order to verify the performance of process units and information on streams. Based on the simulation results, changes to stream flow rates, utilities, and equipment were made in consideration for general practicality, project objective, and greater profitability. Several iterations of simulation-optimization took place before a final design could be determined. The final design was entered into the CAPCOST spreadsheet where the fixed capital investment, annual revenue and cost of manufacturing were all estimated which could then be coupled with the financial information provided by the assignment to determine the NPV, rate of return and payback period for the new processing plant. 

# Results

The process flow diagram is shown in Figure 1. 

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Labeled_PFD_Image_Final.PNG)
<div align="center"> Figure 1: PFD of the Allyl Chloride Production Facility </div>
<br>
<p>Propylene feed is heated by a natural gas heater, H-601, and mixed with chlorine before being fed to the fluidized-bed reactor R-601. The reactor temperature is controlled at 511°C with a Dowtherm cooling cycle that comes paired with the reactor, which includes the cooler E-601 and pumps P-601 A/B. The reactor must be run at high temperature in order for the formation of allyl chloride to dominate. The heat of the product stream is used at the waste heat boiler E-602 to turn boiler feed water to low-pressure steam, which can be used on-site or sold. The product stream is then further cooled at the secondary product cooler, E-603, using cooling water to 50 °C and brought to an even lower temperature of -50°C at the separation-prep cooler, E-604, using low-temperature propylene refrigerant. 

<p>The two-phase stream exiting E-604 is sent to the phase separator V-601 where the liquid is taken off and fed to the HCl column, T-601. The overhead of T-601 consists of propylene and hydrogen chloride that were separated from the crude allyl chloride and is then mixed with the vapor stream from V-601 and sent to the HCl absorber using deionized water to separate almost all hydrogen chloride from propylene exit in the bottoms as 31.5 wt%, or 20° Baumé, aqueous HCl. Crude allyl chloride from T-601 is fed to the propylene tower T-603 where propylene is separated overhead and mixed with propylene exiting T-602 and fed to the activated carbon adsorption vessel, V-603, to remove all residue water and hydrogen chloride. The purified propylene then passes through a pair of compressors and coolers before getting recycled to propylene storage. 

<p>The bottoms product of T-603 is fed to the chloropropene tower T-604 where chloropropene is taken off in the overhead stream as a by-product. The bottoms stream from T-604 is fed to the allyl chloride tower, T-605; the overhead product of T-605 is highly purified (99.9% by mole) allyl chloride at 55°C which is sent to storage. The bottoms product of T-605 is another by-product stream containing several types of dichloropropene, categorized as mixed chlorides.

<p>Stream tables and summaries of major equipment are shown in Tables 1 and 2, respectively. 

**Table 1: Process Stream Table**

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_1-14.png)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_15-18.PNG)
<br>

**Table 2: Major Equipment Summary**

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Reactor.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_FiredHeater.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Towers.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Vessels.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Pumps.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Compressors.PNG)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Exchangers.PNG)

After the reactor section, products enter the separation section which is defined by a series of columns and contains the remainder of the streams (4 through 18). These columns are specific to separating different components produced in the reactor, and creating the various product streams.

First, the two-phase stream 4 from the reactor section enters V-601, an allyl chloride phase separator. This sends a vapor phase to the bottom of an absorption tower, T-602, and a liquid phase to a distillation column in stream 7. The top product from this distillation column is combined with the vapor from V-601 headed to the absorption tower after a HCl vaporizer. This stream is primarily HCl and propylene. The bottoms of T-601 is fed into T-603 in stream 7. This stream contains a small amount of propylene that will be seperated in T-603 as well as all of the chlorinated hydrocarbon products which will exit in stream 14 as bottoms product. The absorption tower, T-602 has an outlet HCl stream. This stream, because of its acidity adds an additional cost of disposal to the CAPCOST economic analysis. The other outlet from the absorption tower is an almost pure vapor propylene stream. This must be recycled to reduce costs, so pressure is increased and the stream is cooled by a set of condenser and heat exchanger units. Stream 14, the bottoms product of T-603 heads to a pair of distillation collumns, T-604 and T-605 for the final separation. The three resulting streams are all considered products from the plant. chloropropene is removed first as a top product from T-604. The remainder exits from the bottom in stream 16 to T-605 where Allyl chloride is the top product and the mixed chlorides exit from the bottoms in streams 17 and 18.)

Each separation tower comes with a reflux drum that serves to maintain control of phases and flowrates through the process. All pumps in the process save for the Dowtherm pump serve only to overcome pressure loss in the piping and move streams along to the next unit, therefore do not have high operating pressure or power requirement. The majority of heat exchangers operate at moderate pressure and low/moderately high temperature and thus do not have strict requirements on material outside of consideration for corrosion.
<br>

All major pieces of equipment listed in the above Table were entered into CAPCOST to determine a bare module cost, an estimated grassroots cost, and an estimated annual utilities cost. CEPCI 397 was used for all CAPCOST analysis. Raw materials and products were priced using information from the assignment memo and the class textbook, Analysis, Synthesis and Design of Chemical Processes by Richard Turton, 4th Edition, and entered into CAPCOST. Details can be found in Table x and x below.
<br>

**Table 3: Equipment Grassroots Costs and Annual Utility Costs**
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Equipment_utilities_final.png)
<br>

**Table 4: Material Pricing in CAPCOST**
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/materials_final.png)
<br>
<br>

With the costs of all major equipment, utilities and materials estimated and numerous economic parameters specified in the assignment memo, we used the CAPCOST spreadsheet to generate an estimation on the annual revenue and cost of manufacturing and the discounted cash flow diagram, as shown in Table x and Figure x below. To summarize, the process has a fixed capital investment of $10,000,000, an annual revenue of $42,100,000, and an annual COMd of $38,300,000. The NPV of the project is $9,300,000 with a discounted rate of return of 19.8% and a payback period of 3.8 years. 
<br>
<br>

**Table 5: COMd estimation in CAPCOST**
<br>
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_CAPCOST_Economic_Parameters.PNG)
<br>
<br>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_CAPCOST_Discounted_CFD.PNG)
<div align="center"> Figure 2: Discounted Cash Flow Diagram of the Allyl Chloride Facility </div>


# Discussion

According to the assignment, due to the lack of kinetics data, the reactor unit was not to be modified in our design. There was also no exact match for the reactor unit in the simulation of Aspen. We worked around this issue by modeling the unit as a plugged-flow reactor which returned appreciably similar results to the real reactor unit, such that we felt confident in proceeding. One discovery of note is that the reactor is designed to convert all chlorine fed which causes the simulation software gives a warning when it finds a lack of reactants at certain parts within the reactor: this occurrence should not, and in fact, did not hamper the accurate convergence of the simulation. The reactor is also sufficiently large that somewhat higher flowrates to it would not affect the total conversion of chlorine. It was also discovered that, at an operating temperature above 500°C, the formation of carbon in the reactor is effectively halted and had no impact on the mass balance; therefore, it was not included in the process.

The design of the process surrounding T-601, T-602, and T-603 (The absorber section) remains consistent with the design of the original plant. One attempt to optimize this section involved increasing and decreasing the operating pressure of column T-601 in order to reduce the duties of the column's condenser (E-606) and reboiler (E-605), but it was found that the original operating pressure of 1.5 bar yielded the lowest duties for both the condenser and reboiler. Another means of optimization involves reducing the amount of refrigerant required, which could be accomplished by reducing the operating pressure of the crude allyl chloride heat exchanger (E-604) from 2.09 bar to 1.5 bar. While this does reduce the duty by almost 200 MJ/hr, The savings in utilities amount to only $24,000 annually, or a 0.2% reduction in annual utility costs. In order to successfully simulate this process using Aspen Plus, the absorber T-602 needed to be modeled differently. In the actual process, deionized water from the top of the absorber will be able to remove the HCl from the feed stream, but in the simulation, the designated absorber block fails to remove any HCl from the feed. Some alternatives were investigated, such as adding a salt to the feed, but this required unrealistic quantities of salt and it removed almost half of the propylene from the feed as well. To properly simulate the removal of HCl, a separator block was used in place of the absorber block. The vessel used after the absorber (V-603 A/B) was also modeled using a separator block due to complications involved with modeling a vessel filled with activated carbon.

The final separation section concerns two tray distillation columns. These are meant to create three product streams, streams 15, 17, and 18. Streams 15 and 18 are chloropropene by-product and mixed chloride products respectively. These are both the result of side reactions occurring in the reactor section. Fortunately, we can sell these products per the specifications given in the problem statement table C.7. This helps offset some of the material purchasing costs. Stream 17 is the desired allyl chloride product and must be separated from the mixed chloride products. Allyl chloride is the light key component, so it exits from the top of the second distillation column. Computationally, the design of these towers was assisted heavily by ASPEN. A level one tower was used first to determine appropriate column heights and reflux ratios. The final simulation used level two towers specified in the results section. 

# Conclusions & Recommendations

Overall, the existing design proved adequate - stream flow rates had to be increased in order to scale up the production to reach the company's goals, and adjustments to operating pressures were made to a few separation towers and heat exchangers, but no major modifications or replacements were necessary. The designed facility produces 22,000 tons/yr of allyl chloride for an 8300-operating-hour year, with a fixed capital investment of $10,000,000, annual operating cost of $38,300,000 and annual revenue of $42,100,000. The project has an NPV of $9,300,000 based on the company's 10% internal hurdle rate, a discounted rate of return of 19.8% and a payback period of 3.8 years. 

It is worth noting that the price of propylene has seen fluctuations over the past years and risen considerably while the selling price of allyl chloride did not increase notably. Such changes in material prices could negatively impact the plant's profitability. Additionally, even though corrosion-resistant materials are chosen for any equipment that comes into contact with hydrogen chloride in the design, there is still the possibility of damage to equipment and piping, and there may be additional expenses associated with maintenance.

# References

1. Turton, R. (2012). Analysis, synthesis, and design of chemical processes (4th ed., Prentice-Hall international series in the physical and chemical engineering sciences). Upper Saddle River, NJ: Prentice Hall.


# Appendix
1. Operating labor cost
<br>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/CostOL_final.png)

<br>
2. Heat Duty Optimization by Manipulating T-601 Operating Pressure

![T-601 Optimization](https://user-images.githubusercontent.com/59639743/77019748-c4de1900-693e-11ea-8d66-4c39409339f6.JPG)
<div align="center"> Figure A.1: Tower T-601 Optimization </div>
<br>
A parametric optimization around the HCl column T-601 revealed that the utility requirements for its condenser and reboiler could not be lowered by changing the operating pressure of the column. The base case of 1.5 bar allows for the lowest condenser and reboiler duty, and any pressure outside of the range 1.5 - 2.1 bar requires the installation of an additional pump to prevent cases of higher downstream pressure.
<br>
<br>

3. Condenser Heat Duty Optimization by Manipulating E-604 Operating Pressure

![E-604 Optimization](https://user-images.githubusercontent.com/59639743/77034956-89f0db00-6968-11ea-9850-9e91ebb76156.JPG)
<div align="center"> Figure A.1: Heat Exchanger E-604 Optimization </div>
<br>
In the original design, crude allyl chloride is fed to the absorber section at 2.09 bar, which is then cooled by the condenser E-604. By lowering the operating pressure of E-604 to 1.5 bar, the heat duty lowers, which reduces the amount of refrigerant required to cool the crude allyl chloride to -50 °C. The pressure is not lowered beyond 1.5 bar in order to prevent downstream pressures from being larger than those upstream, as this would require adding a pump to the process.

This section contains your detailed calculations, computer programs, etc. A specific Table of Contents for the appendix is essential so the reader can easily find a particular calculation. Therefore, pages in the appendix must also be numbered. This numbering may be continuous with the main report, or you may start over. You may also choose to start numbering over for each appendix. If you do the latter, be sure to use a letter indicating the appendix in which the page is contained (e.g., page B-5 means page 5 of Appendix B). Include a copy of the full Aspen report (including the flowsheet) for your final case at the end.

# Equations
Equations may be used in different parts of a report, as needed. The proper format for equations is as follows. Equations are usually centered. All equations are numbered serially, with the equation number, usually right-justified. Only the number appears, either in parenthesis or in brackets. Just as with figures and tables, equations should be cited by number. Similarly, Equation # is a proper name and should be capitalized. It is not usual to refer to an equation by number before it appears.
