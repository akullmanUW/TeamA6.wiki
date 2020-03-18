# Response Memorandum

TO: Chad Curtis, VP Engineering <br>
<p>FROM: John Lu, Andrew Kullman, & Tommy Yoo, Junior Process Engineers <br>
<p>RE: Allyl Chloride Facility <br>
<p>DATE: March 19th, 2020 <br>
<p>COPIES: Griffin Ruehl, Senior Process Engineer <br>
Jack Rumpt, Senior Process Engineer <br>
<p>ATTACHMENTS: Report “Design and Optimization of a New 20,000-Metric-Tons-per-Year Facility to Produce Allyl Chloride at La Nueva Cantina, Mexico” <br>

In response to our assignment to design and optimize a new allyl chloride facility, attached is a report that details our study on the production of 2,2000 ton per year of 99.9 wt% allyl chloride via the high temperature chlorination of propylene. Based on the economic and operational constraints provided in the assignment, the process has a net present value (NPV) of $9,100,000, a discounted rate of return of 24.8% and a discounted payback period of 3.0 years. The fixed capital investment is estimated at $9,900,000 and the annual operating cost is $38,300,000/yr. A summary of all major pieces of equipment, operating costs, and other relevant economic and process information can be found in the report. 


# Title Page
### Appendix C. Project 2. Design and Optimization of a New 20,000-Metric-Tons-per-Year Facility to Produce Allyl Chloride at La Nueva Cantina, Mexico
### Prepared by: Andrew Kullman, John Lu, Tommy Yoo
Report compiled for CHEME 485 Process Design I Final Project
Due 3/19/2020

# Abstract

In response to the company's goal of expanding the allyl chloride production, we are tasked with designing and optimizing a new, 20,000-metric-ton-per-year allyl chloride production facility in La Nueva Cantina, Mexico. The facility uses the synthesis reaction of propylene and chlorine in a high temperature fluidized-bed reactor to produce allyl chloride and small amounts of other chloride by-products.
 
We referred to the company’s existing allyl chloride facility as a guideline in design but made minor changes to accommodate the new production objective and certain economic circumstances that differ from those revolving the design of the old plant, the raw material cost, for example. The simulation software Aspen was used to generate and/or verify decisions on adjustments to stream flow rates, equipment specifications, etc. Several iterations of simulations and optimization were performed. Changes made to the existing design were mostly focused on equipment that involve large utility costs, such as high-power compressors and high-duty heat exchangers.

The final design of the facility’s estimated grassroots cost is $9,900,000, with an estimated yearly revenue of $42,100,000 and operating cost of $38,300,000. Using economic constraints provided by the assignment memo: 10% internal hurdle rate, 15% taxation rate, 2-year construction period, 15-year facility life and a 7-year MACRS depreciation schedule, the project’s net present value (NPV) is estimated to be $9,100,000, with a discounted rate of return at 24.8% and a payback period of 3.0 years. 



# Introduction

The assigned objective of this project is to design and optimize a new production facility that produces allyl chloride on a 20,000-metric-ton-per-year basis through the synthesis reaction between propylene and chlorine. A process flow diagram of a previously built allyl chloride facility is provided, and any part of the process except the reactor unit can be altered with the overall purpose of maximizing the project's net present value (NPV).

The original process from the old plant is put to simulation in Aspen in order to verify the performance of process units and information on streams. Based on the simulation results, changes and tweaks to stream flow rates, utilities, and equipment were made in consideration for general practicality, project objective, and greater profitability. Several iterations of simulation-optimization took place before a final design could be determined. 

This design was entered into the CAPCOST spreadsheet where utilities, cost of manufacture and cost of labor were all calculated. This information was coupled with the financial information provided to determine the NPV for the processing plant. 

# Results
Below in Figure X is a PFD of our designed process (3/19/2020)
<div align="center">Figure x: Process Flow Diagram</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Labeled_PFD_Image_Final.PNG)

Major inlets into the process are propylene, chlorine, and deionized water. The outlets streams are a hydrochloric acid waste stream, a mixed chlorides by-product stream, a chloropropene by-product stream, a recycled propylene stream, and the allyl chloride product stream. The details of each stream are included in Table X below. 
<div align="center">Table x: Process Stream Table</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_1-14.png)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_15-18.PNG)

The following lists detail the equipment that is used in this plant.

The reactor section involves streams 1 through 4. As mentioned, the design for this section is fixed. Propylene is heated by a natural gas heater and mixed with chlorine before being fed to a fluidized-bed type reactor. The reactor is cooled with a cooling water heat exchanger and pump loop while products exit and are cooled by a waste heat boiler and another heat exchanger. The waste heat boiler uses boiler feed water and creates low pressure steam, which is used in other areas of the plant. 

The equipment parameters for the specified reactor section are:
<div align="center">Figure x: Reactor Section Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Reactor.PNG)

After the reactor section, products enter the separation section which is defined by a series of columns and contains the remainder of the streams (4 through 18). These columns are specific to separating different components produced in the reactor, and creating the various product streams.

First, the two-phase stream 4 from the reactor section enters V-601, an allyl chloride phase separator. This sends a vapor phase to the bottom of an absorption tower, T-602, and a liquid phase to a distillation column in stream 7. The top product from this distillation column is combined with the vapor from V-601 headed to the absorption tower after a HCl vaporizer. This stream is primarily HCl and propylene. The bottoms of T-601 is fed into T-603 in stream 7. This stream contains a small amount of propylene that will be seperated in T-603 as well as all of the chlorinated hydrocarbon products which will exit in stream 14 as bottoms product. The absorption tower, T-602 has an outlet HCl stream. This stream, because of its acidity adds an additional cost of disposal to the CAPCOST economic analysis. The other outlet from the absorption tower is an almost pure vapor propylene stream. This must be recycled to reduce costs, so pressure is increased and the stream is cooled by a set of condenser and heat exchanger units. Stream 14, the bottoms product of T-603 heads to a pair of distillation collumns, T-604 and T-605 for the final separation. The three resulting streams are all considered products from the plant. chloropropene is removed first as a top product from T-604. The remainder exits from the bottom in stream 16 to T-605 where Allyl chloride is the top product and the mixed chlorides exit from the bottoms in streams 17 and 18.  

<div align="center">Figure x: Separation Towers Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Towers.PNG)

Several vessels exist in the plant, both as reflux drums in the towers and as storage and mixing containers. These are crucial to maintaining control of phases through the process.  
<div align="center">Figure x: Vessels Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Vessels.PNG)

Pumps are used in the plant to regulate pressure by accounting for pressure drop in pipes as product moves between units.
<div align="center">Figure x: Pumps Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Pumps.PNG)

Two compressors are used to modify the pressure of the propylene. The reactor does not operate at 100% efficiency, and as such, it is desirable to recover and reuse the un-reacted propylene. Propylene is provided to the process at a high pressure so it also necessary to pressurize the propylene before returning  it.
<div align="center">Figure x: Compressor Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Compressors.PNG)

Heat exchangers are used in multiple places in the process, using a variety of utilities. Of note, E-602, which is included in the reaction section, uses boiler feed water and creates low pressure steam. This can be used elsewhere in the factory, reducing the total low pressure steam requirement. All of the distillation columns use refrigerated water in their condensers and low pressure steam in their reboilers. The refrigerated water used in these towers is colder than what is commonly available from utility companies. This plant uses a heat exchanger loop detailed in the above PFD. Implementation of the loop is beyond the scope of this report.
<div align="center">Figure x: Heat Exchanger Equipment</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Exchangers.PNG)
 
Equipment, including the predetermined reactor section, was entered into CAPCOST to determine price and utility of the equipment. CEPCI 397 was used for all CAPCOST analysis. 

Raw materials were entered and costed using values available in the class textbook. 
<div align="center">Table x: Material costs tabulated in CAPCOST</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/materials_final.png)
Equipment cost and their corresponding utilities are summarized in the table below. 
<div align="center">Table x: Equipment cost manufacturing and utility costs</div>

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Equipment_utilities_final.png)

Economic analysis using the parameters provided in the problem resulted in the following cash flow diagram.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/cfd_temp.png)


# Discussion

Now you go into more detail. This section is for the reader who still wants more information and is willing to read still further. Here you discuss the reasons for making choices and the reasons for discarding alternatives. This is where you discuss any optimization that was done. You might also discuss non routine or unique computational aspects.

The reactor section of this processing plant was specified by parameters given in project 1 of appendix C from the textbook. This project is closely linked to ours in that it is regarding the same company’s production of allyl chloride, but instead focuses on increasing production from the reactor. The reactor section was modeled in ASPEN using a regular heat exchanger for the fired heater and a plug flow reactor for the reaction unit. This gave us appreciably similar production from the reactor and corresponding units. 

The design of the process surrounding T-601, T-602, and T-603 (The absorber section) remains consistent with the design of the original plant. One attempt to optimize this section involved increasing and decreasing the operating pressure of column T-601 in order to reduce the duties of the column's condenser (E-606) and reboiler (E-605), but it was found that the original operating pressure of 1.5 bar yielded the lowest duties for both the condenser and reboiler. Another means of optimization involves reducing the amount of refrigerant required, which could be accomplished by reducing the operating pressure of the crude allyl chloride heat exchanger (E-604) from 2.09 bar to 1.5 bar. While this does reduce the duty by almost 200 MJ/hr, The savings in utilities amount to only $24,000 annually, or a 0.2% reduction in annual utility costs. In order to successfully simulate this process using Aspen Plus, the absorber T-602 needed to be modeled differently. In the actual process, deionized water from the top of the absorber will be able to remove the HCl from the feed stream, but in the simulation, the designated absorber block fails to remove any HCl from the feed. Some alternatives were investigated, such as adding a salt to the feed, but this required unrealistic quantities of salt and it removed almost half of the propylene from the feed as well. To properly simulate the removal of HCl, a separator block was used in place of the absorber block. The vessel used after the absorber (V-603 A/B) was also modeled using a separator block due to complications involved with modeling a vessel filled with activated carbon.

The final separation section concerns two tray distillation columns. These are meant to create three product streams, streams 15, 17, and 18. Streams 15 and 18 are chloropropene by-product and mixed chloride products respectively. These are both the result of side reactions occurring in the reactor section. Fortunately, we can sell these products per the specifications given in the problem statement table C.7. This helps offset some of the material purchasing costs. Stream 17 is the desired allyl chloride product and must be separated from the mixed chloride products. Allyl chloride is the light key component, so it exits from the top of the second distillation column. Computationally, the design of these towers was assisted heavily by ASPEN. A level one tower was used first to determine appropriate column heights and reflux ratios. The final simulation used level two towers specified in the results section. 

# Conclusions

Nothing new is presented in this section. You should reiterate your important conclusions, which may have already been stated in the abstract, the executive summary, and/or the letter of transmittal. Usually these will involve dollars and process modifications. Be concise and clear; avoid lengthy paragraphs. Once again, remember the bottom line!

# Recommendations

We would recommend an analysis on the reactor section. One of the largest costs is the fired heater, which itself has a grass roots cost of 1.75 million dollars and annual utilities cost of almost 750 thousand dollars. Additionally, the reactor itself is expensive. Different reactor types and configuration should be looked into along with how CAPCOST is used to cost the reactor. It is approximated here as a heat exchanger which could be wildly inaccurate. 

The compressors are rather expensive and an alternative pressurizing process or utilization of propylene at lower pressures should be investigated.  

Running the simulations with different thermodynamic methods would be interesting. Chlorine is a halogen and is known to complicate calculations in certain methods. SRK might not be the most suitable method, or at least not for every unit.

# References

References may be listed by number, and cited in the text by this number, either as a superscript or as a number in parentheses or in brackets (preferred). Another method is to cite the reference by the author and year. You should consult the end of a chapter or the end of the book in any of your chemical engineering texts for the correct citation format. No references should appear that are not specifically cited in the report. Software should never be referenced unless you use it as a source of data.

# Other Sections (Environmental Concerns)

Sometimes, especially for longer reports, specialized additional sections are included, such as: Safety, Assumptions, Environmental Concerns, Risks, etc. The author should check with the prospective users of the document to determine the appropriate additional sections and what these sections should include.

# Appendix

1. Operating labor cost
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/CostOL_final.png)

This section contains your detailed calculations, computer programs, etc. A specific Table of Contents for the appendix is essential so the reader can easily find a particular calculation. Therefore, pages in the appendix must also be numbered. This numbering may be continuous with the main report, or you may start over. You may also choose to start numbering over for each appendix. If you do the latter, be sure to use a letter indicating the appendix in which the page is contained (e.g., page B-5 means page 5 of Appendix B). Include a copy of the full Aspen report (including the flowsheet) for your final case at the end.

# Equations
Equations may be used in different parts of a report, as needed. The proper format for equations is as follows. Equations are usually centered. All equations are numbered serially, with the equation number, usually right-justified. Only the number appears, either in parenthesis or in brackets. Just as with figures and tables, equations should be cited by number. Similarly, Equation # is a proper name and should be capitalized. It is not usual to refer to an equation by number before it appears.
