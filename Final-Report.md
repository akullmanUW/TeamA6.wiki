# Letter of Transmittal

This is a memorandum (if internal) or a letter (if external) to the appropriate person identifying the report. The report is actually an enclosure to this letter. Remember to refer to the original memorandum or problem statement. In order to get the reader’s attention, writing several sentences summarizing the bottom line is essential. You should always sign or initial this memo or letter. This letter stands alone. It contains no figures or tables, and does not reference any figures or tables contained within the report.

Our assignment is to design a new, 20,000-metric-ton-per-year allyl chloride production facility in La Nueva Cantina, Mexico. The facility produces allyl chloride from the synthesis reaction of propylene and chlorine in a fluidized-bed reactor. 
Enclosed is a detailed report on our project. To summarize, we largely referred to the company’s existing allyl chloride facility in process design but made minor changes to accommodate the new production objective and other differing economic circumstances. The estimated grassroots cost of the facility is $9,900,000, with an estimated yearly revenue of $42,100,000 and operating cost of $38,300,000. Using a 10% internal hurdle rate, 15% taxation rate, 2-year construction period, 15-year facility life and a 7-year MACRS depreciation schedule, the project’s net present value (NPV) comes to $9,100,000, with a discounted rate of return at 24.8% and a payback period of 3 years. 

# Title Page
### Appendix C. Project 2. Design and Optimization of a New 20,000-Metric-Tons-per-Year Facility to Produce Allyl Chloride at La Nueva Cantina, Mexico
### Prepared by: Andrew Kullman, John Lu, Tommy Yoo
Report compiled for CHEME 485 Process Design I Final Project
Due 3/17/2020

# Abstract

An abstract or executive summary should start on a new page and nothing else should appear on the same page.

An executive summary is essentially a long abstract. Whereas an abstract is usually less than one typed page, an executive summary may be several pages. An executive summary is usually reserved for a very long report, while an abstract is appropriate for shorter reports. Very long reports may have executive summaries approaching ten pages. It is probably best for the executive summary to be less than 10% of the total report length. For our reports, an abstract is appropriate.

At times, an entire report may be an executive summary plus appendices, usually if the report is short. This is essentially a short report without an abstract. In this case, the executive summary should have the same organization as a full report, without separate section headings. It should include key figures and tables, but need not include as much discussion as the full report. The results section may be abbreviated, with additional tables and figures well organized in the appendix. A key difference between an abstract and an executive summary is that an abstract stands alone. It contains no figures or tables, only rarely contains an equation, and does not refer to any figures or tables contained within the report.

Either an abstract or an executive summary should convey to the reader, in a rapid and concise manner, what you did, what you conclude, and what you recommend. This is for the reader who may not read any further or for the reader who is deciding whether or not to read any further. Summarize the bottom line; do not discuss computational details unless they are unique and applicable beyond the report at hand. In an executive summary (but not in an abstract), do not be afraid to use a few well chosen graphs, pie charts or histograms to emphasize your important points, but choose these wisely in order to keep the length of the executive summary down.

These instructions suggest that the contents of the abstract and letter of transmittal are similar. Since both sections are supposed to provide a summary of important conclusions, there will be significant repetition of content. The abstract usually contains more information than the letter of transmittal.

# Introduction

This is for the reader who continues past the abstract. The introduction is a one or two paragraph summary of what was assigned, what was done, and, (very briefly) how it was done. A summary of the constraints on the problem is appropriate, as well as some perspective on the specific problem in the context of the larger business picture. There should be no results or conclusions in the Introduction section.

The assigned objective of this project is to design and optimize a new production facility that produces allyl chloride on a 20,000-metric-ton-per-year basis through the synthesis reaction between propylene and chlorine. A process flow diagram of a previously built allyl chloride facility is provided, and any part of the process except the reactor unit can be altered with the overall purpose of maximizing the project's net present value (NPV).

The original process from the old plant is put to simulation in Aspen in order to verify the performance of process units and information on streams. Based on the simulation results, changes and tweaks to stream flow rates, utilities, and equipment were made in consideration for general practicality, project objective, and greater profitability. Several iterations of simulation-optimization took place before a final design could be determined. Overall, the design of the existing plant proves to be a relevant and valuable guideline and the majority of the current design resembles its predecessor.

# Results
What follows is a PFD of our process (3/17/2020)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Labeled_PFD_Image_Final.PNG)
From left to right are the reactor section and a series of separation columns. The details of each stream are included in the stream tables below. 
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_1-14.png)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_15-18.PNG)

The below lists detail the equipment that is used in this plant. The equipment parameters for the reactor section given are:
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Reactor.PNG)

After the reactor section, products enter the seperation section which is defined by a series of columns. These columns are specific to separating different components. and creating the varied product streams.

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Towers.PNG)

Several vessels exist in the plant, both as reflux drums in the towers and as storage and mixing containers. These are crucial to maintaining control of phases through the process.  

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Vessels.PNG)

Pumps are used in the plant to regulate pressure by accounting for pressure drop in pipes as product moves between units.

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Pumps.PNG)

Two compressors are used to modify the pressure of the propylene. The reactor does not operate at 100% efficiency, and as such, it is desirable to recover and reuse the un-reacted propylene. Propylene is provided to the process at a high pressure so it also necessary to pressurize the propylene before returning  it.

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Compressors.PNG)

Heat exchangers are used in multiple places in the process, using a variety of utilities. Of note, E-602, which is included in the reaction section, uses boiler feed water and creates low pressure steam. This can be used elsewhere in the factory, reducing the total low pressure steam requirement. All of the distillation columns use refrigerated water in their condensers and low pressure steam in their reboilers. The refrigerated water used in these towers is colder than what is commonly available from utility companies. This plant uses a heat exchanger loop detailed in the above PFD. Implementation of the loop is beyond the scope of this report.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Exchangers.PNG)
 
Equipment, including the predetermined reactor section, was entered into CAPCOST to determine price and utility of the equipment. CEPCI 397 was used for all CAPCOST analysis. 

Raw materials were entered and costed using values available in the class textbook. 
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/materials_final.png)

Equipment cost and their corresponding utilities are summarized in the table below. 

![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Equipment_utilities_final.png)

Economic analysis using the parameters provided in the problem resulted in the following cash flow diagram.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/cfd_temp.png)


# Discussion

Now you go into more detail. This section is for the reader who still wants more information and is willing to read still further. Here you discuss the reasons for making choices and the reasons for discarding alternatives. This is where you discuss any optimization that was done. You might also discuss non routine or unique computational aspects.

# Conclusions

Nothing new is presented in this section. You should reiterate your important conclusions, which may have already been stated in the abstract, the executive summary, and/or the letter of transmittal. Usually these will involve dollars and process modifications. Be concise and clear; avoid lengthy paragraphs. Once again, remember the bottom line!

# Recommendations

We would recommend and analysis on the reactor section. One of the largest costs is the fired heater, which itself has a grass roots cost of 1.75 million dollars and annual utilities cost of almost 750 thousand dollars. 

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
