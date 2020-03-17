# Letter of Transmittal

This is a memorandum (if internal) or a letter (if external) to the appropriate person identifying the report. The report is actually an enclosure to this letter. Remember to refer to the original memorandum or problem statement. In order to get the reader’s attention, writing several sentences summarizing the bottom line is essential. You should always sign or initial this memo or letter. This letter stands alone. It contains no figures or tables, and does not reference any figures or tables contained within the report.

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

The assigned objective of this project is to design and optimize a new production facility that produces allyl chloride on a 20,000-metric-ton-per-year basis through the synthesis reaction between propylene and chlorine. 
Referring to the process flow diagram of a previously built allyl chloride facility, the process is put to simulation in Aspen in order to verify the performance of process units and information on streams and determine the appropriate specifications on equipment. With information from the simulated process, the revenue, costs of construction and costs of operation can then be estimated and combined, along with pre-determined internal hurdle rate, depreciation period, taxation rate and project life, to generate a net present value (NPV) of the project which evaluates the project's profitability. 

# Results
What follows is a PFD of our process (3/17/2020)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Labeled_PFD_Image_Final.PNG)
From left to right, you have the reactor block from project one, the separating section, and the refrigeration loop. The details of each stream are included in the stream tables below. 
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_1-14.png)
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Streams_15-18.PNG)

The below lists detail the equipment that is used in this plant. The equipment parameters for the reactor section given are:
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Reactor.PNG)
After the reactor section, products enter the seperation section which is defined by a series of columns. These columns are specific to separating different components. and creating the varied product streams.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Towers.PNG)
Several vessels exist in the plant, both as reflux drums in the towers and as storage and mixing containers. These are crucial to maintaining control of phases through the process.  
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Vessels.PNG)
Several pumps exist in the plant primarily to regulate pressure by accounting for pressure drop in pipes as product moves between units.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Pumps.PNG)
Two compressors are used to modify the pressure of the propylene. The reactor does not operate at 100% efficiency, and as such, it is desirable to recover and reuse the un-reacted propylene. Propylene is provided to the process at a high pressure so it also necessary to pressurize the propylene before returning  it.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Compressors.PNG)
Heat exchangers are used in multiple places in the process to using a variety of utilities. Of note, E-602, which is included in the reaction section, uses boiler feed water and creates low pressure steam. This can be used elsewhere in the factory, reducing the total low pressure steam requirement. All of the distillation columns use refrigerated water in their condensers and low pressure steam in their reboilers. The refrigerated water used in these towers is colder than what is commonly available from utility companies. This plant uses a heat exchanger loop detailed in the above PFD. Implementation of the loop is beyond the scope of this report.
![](https://github.com/akullmanUW/TeamA6/blob/master/Final%20Aspen%20and%20Visio%20Files/Final_Equipment_Exchangers.PNG)
 
Manufacturing cost summary. Yearly revenue and expense (income from product sales, expenses for raw materials, utilities [itemized], equipment costs if calculated as an annual cost, personnel, etc.) must be included.
Investment summary. The cost to build and install plant now (if appropriate to goals of the problem). This should be itemized by piece of equipment.
Equipment summary. A listing of equipment to be purchased and installed, with specifications required. This could be combined with 4. if not too long.
The above should not appear without description. This section is held together by prose that provides the reader with a road map through the tables and figures of 1-5 above.

Mention the PDF early in the prose of this section and refer to it often.

Whichever you choose, figures and tables have a specific format. They are numbered in the order in which they appear in the report. They should appear on the pages immediately following where they are first cited in the prose. If a figure or table is not cited, it should appear in the report. Tables have a title at the top. Figures have a caption at the bottom, which, if a graph, should not simply repeat the axes (unacceptable: y vs. x; good: Plot illustrating…). Nothing should appear at the top of a figure. The fact that most software puts a figure title at the top is not a reason for you to have a title at the top. When you refer to a figure or figure or table, Figure #, Stream #, or Table # should be considered a proper name and, therefore, capitalized.

Figures can be scatter plots, bar charts, or pie charts. Use scatter plots when the independent variable (x-axis) is quantitative e.g. temperature. Use bar charts when a non-quantitative independent variable is being plotted, e.g. cost (y-axis) vs. case study number or piece of equipment (x-axis). Use pie charts when relative amounts of quantities are being compared, and the quantities form a whole e.g. distribution of capital costs between individual equipment.

When pie charts are used, the total quantity (corresponding to the whole pie) should be in a legend or outside the pie. Each slice should contain the percentage of the pie. When graphs are used, do not use “line charts” (where the x-axis has tick marks at irregular intervals) when the independent variable is numerical. Numbers on axes should all have the same number of decimal places. Increasing magnitude should always be to the right (x-axis) and up (y-axis).

Avoid using 3-dimensional bar charts or scatter plots, especially when only two variables are used, i.e., if there is only one independent variable. Three-dimensional figures are very difficult to read. That your software uses 3-d plots as a default option is not a good reason to use them.

For axes, use ranges in appropriately round numbers, i.e., from 0 to 20, not from 3.47 to 19.993. If possible, include zero in your scale for the proper perspective.

For plot axes and tables of figures, use the appropriate number of significant figures.

It is perfectly acceptable to use numbers in the written report. They are expected in a technical report, as are symbols. Learn to use the symbols in your word processor. For example, use 5°C, not five degrees C. Include lead zeroes in all numbers less than one, e.g., 0.25 instead of .25. When columns of figures are used (and these should be used sparingly), each figure in the column must have the same units. If a total is shown, it should be the sum of all numbers above it. Columns should be lined up by the decimal point or by where the decimal point would be.

When reporting large costs, millions of dollars, for example, present no more that three or four significant figures. Just because your spreadsheet reports ten or more significant figures is no reason to present all of them. It is ludicrous to present a preliminary design down to the penny. Remember that people do not expect dollar figures to be in scientific notation. One million dollars should appear as $1 million or $1,000,000.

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

This section contains your detailed calculations, computer programs, etc. A specific Table of Contents for the appendix is essential so the reader can easily find a particular calculation. Therefore, pages in the appendix must also be numbered. This numbering may be continuous with the main report, or you may start over. You may also choose to start numbering over for each appendix. If you do the latter, be sure to use a letter indicating the appendix in which the page is contained (e.g., page B-5 means page 5 of Appendix B). Include a copy of the full Aspen report (including the flowsheet) for your final case at the end.

# Equations
Equations may be used in different parts of a report, as needed. The proper format for equations is as follows. Equations are usually centered. All equations are numbered serially, with the equation number, usually right-justified. Only the number appears, either in parenthesis or in brackets. Just as with figures and tables, equations should be cited by number. Similarly, Equation # is a proper name and should be capitalized. It is not usual to refer to an equation by number before it appears.
