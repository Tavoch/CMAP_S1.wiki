Data Analysis Task for Research Analyst Applicants
This document outlines a typical data analysis task required of a Research Analyst at CMAP. It is
generally expected that such an analysis would be automated by writing a script (or series of scripts) –
typically in Python and/or R, although other languages are fine if they get the job done. For this
particular assignment, CMAP is asking applicants to write and submit python code that performs the
task described below. This code will be carefully reviewed by CMAP staff prior to an interview, so it is
expected to be well documented.
In addition to providing code, we are asking for a written summary describing the analysis and the
results with a high degree of technical detail. Please limit your summary to one page in length. CMAP
staff routinely document analyses on an internal wiki site, to share and preserve institutional
knowledge. The summary for this task can be provided as a Microsoft Word, PDF or HTML file. (If you
choose to write your code in a Jupyter notebook, the documentation can be included as part of the
notebook – please share both the .ipynb file and a copy exported as PDF or HTML.) The submission may
also be shared as a link to a GitHub repository containing the analysis code and documentation.
Applicants may be asked to discuss their solution during their interview.
Please send all materials as a single zipped file to Connie Taylor at ctaylor@cmap.illinois.gov at least
one full business day prior to your interview.

The Task
Write python code (either in a standalone .py file or in a Jupyter notebook) to download American
Community Survey (ACS) data regarding the age distribution of the population of the CMAP region (i.e.
the seven Illinois counties of Cook, DuPage, Kane, Kendall, Lake, McHenry and Will). Specifically, your
script should:
1. Download county-level data for the seven CMAP counties from ACS detailed table B01001 (“sex
by age”). Data should come from the 2016-2020 5-year ACS sample and be fetched via the
official API – you may use the urllib or requests packages for this, or another python package of
your choosing. You only need to download the variables containing the estimates, not the
corresponding margins of error. (If you need an API key, you can freely obtain one from
https://api.census.gov/data/key_signup.html.) Note that Illinois’ state FIPS code is 17, and the
CMAP counties’ FIPS codes are as follows:
 Cook: 031
 DuPage: 043
 Kane: 089
 Kendall: 093
 Lake: 097
 McHenry: 111
 Will: 197
2. Convert the JSON response from the API request into a pandas DataFrame.
3. Aggregate the data into the following age ranges (with male and female estimates combined):
 0 to 4 years old
 5 to 19 years old
 20 to 34 years old
 35 to 49 years old
 50 to 64 years old
 65 to 74 years old
 75 to 84 years old
 85 years old or older
4. For the CMAP region as a whole (i.e. the seven counties summed), export a CSV table in the
following format for all age ranges (the sample of numbers included below are correct, and you
can use them to verify that you have completed the task successfully):
Age Range Population Percent of Total Population
0 to 4 years old 508895 6.02%
5 to 19 years old 1624354 19.22%
… … …
The Population column should report the total number of people in the CMAP region within a
given age range and sum to 8,451,538. The Percent of Total Population column should report
the share of the region’s population in a given age range and should sum to 100%.
5. Using matplotlib or a similar package, create a pyramid chart to visualize the Percent of Total
Population data, with each age range being represented by a slice of the pyramid. Export this
chart as a PNG file.
In the final ZIP file that you send to CMAP, please include your code (.py/.ipynb/link to repo), output
table (.csv), output chart (.png) and summary (.docx/.pdf/.html).
Note: If you are not able to complete the task using urllib/requests and pandas, feel free to develop your
own solution using other packages. If you do not know python well enough to complete the task, but
think you can perform the analysis in another language (like R), please feel free to do so. The most
important thing is for you to demonstrate your ability to automate tasks such as this.

Questions?
If any clarification is required, please contact Connie Taylor at ctaylor@cmap.illinois.gov.