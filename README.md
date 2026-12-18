# Project 02 Proposal: 

**Team members:** Aaron Joseph

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.

## 1. Problem statement

_Who has the problem, what decision or need it involves, why it matters, and what you expect to find._
* Who: Restaurant owners
* City Health Departments: Knowing if a restaurant with many past failures is likely to not comply again would be important for establishing health inspection policies.
* Restaurants and customers: Knowing the implications of having many adverse health inspections in a restaurants history may help inform customer decisions and force restaurants to have higher health standards.

## 2. Research question

_A clear association between a response and at least one predictor variable._

In Chicago, San Francisco and Los Angeles County, are restaurants who have received more health inspection visits more likely to have poor inspection ratings in the future?

## 3. Data acquisition

_In 1-2 sentences, describe the data you intend to collect and how you will get it._

* I intend to collect publicly available data on health inspections conducted by city Public Health departments. I found one source for the city of Chicago from 2010 to present. Scraping will not be necessary as the data is downloadable as a csv. 

### a. Confirm viability

_Scraping: summarize the "Before You Scrape" checklist. Downloading: citation, link to the documentation, and how the data were originally collected. Collecting it yourself: how you are collecting it and where you are storing it._

* Source: Chicago Food Inspections Dataset.

* Documentation: Chicago Food Inspections Metadata.

* Citation: City of Chicago, Department of Public Health. Food Inspections. Chicago Data Portal.

* The data were originally collected by public-health inspectors who recorded inspection results, violations, establishment information, and inspection dates.

* The downloaded dataset contains 318,552 observations and 17 variables.

* After filtering to relevant Chicago restaurant inspections from 2022–2025, there are 31,482 observations.

* The dataset meets the requirement of at least 200 observations and six usable variables, including categorical and quantitative variables.

* The data come directly from a government source rather than a prepackaged dataset.

### b. Variables of interest

_If you do not have the data yet, list the variables you plan to collect and the exact question text. Include 1) the variable name, 2) data type 3) description. Use bullet points._

* Results — Categorical: Whether the establishment passed, failed, or passed with conditions.

* Inspection Date — Date: Date of inspection, used to determine the month and year.

* Inspection Type — Categorical: Type of inspection, such as Canvass, Complaint, or License.

* Risk — Categorical: Restaurant risk classification (high, medium, or low).

* Facility Type — Categorical: Type of food establishment, used to select restaurants.

* Zip — Categorical: ZIP code of the restaurant.

* Latitude — Quantitative: Geographic latitude of the establishment.

* Longitude — Quantitative: Geographic longitude of the establishment.

* Violations — Text: Description of violations identified during an inspection.

## 4. Data example

_Scraping: a URL and an annotated screenshot. Downloading: a link to your rendered `data_management.pdf` with `glimpse()`. Collecting: a screenshot of one example row._
https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5/about_data


## 5. EDA

_The techniques and functions you plan to use to import, wrangle, visualize, and explore the data, and why each is needed._
* read_csv() — Import the dataset.

* glimpse() — Examine variable types and the dataset structure.

* filter() — Select restaurant inspections from 2022–2025.

* mutate() — Create variables for inspection month, year, and failure status.

* group_by() and summarise() — Calculate inspection failure rates by month, risk classification, and inspection type.

* ggplot() — Create visualizations comparing inspection failure rates throughout the year.

* geom_col() — Create bar charts showing monthly failure percentages.

* geom_line() — Examine changes in monthly failure rates across different years.

* gtsummary::tbl_summary() — Summarize the main variables.

## 6. Modeling

_The models you plan to use, your response and predictor variables, and why the models fit your research question._

* I plan to use logistic regression because the response variable is binary: Pass/Pass with Conditions (0) or Fail (1).

* Response: Inspection failure.

* Predictors: Month, inspection type, risk classification, ZIP code, and year.

* I will first model inspection failure using month alone, then add the other predictors to determine whether seasonal differences remain.

* I will compare predicted failure probabilities across months to identify when restaurants are more likely to fail.

* The model will identify associations rather than prove that any factor causes inspection failure.
  
## 7. Communicate

_How you plan to present your results (website, poster, or short slide presentation)._

* I plan to use logistic regression because the response variable is binary: Pass/Pass with Conditions (0) or Fail (1).

* Response: Inspection failure.

* Predictors: Month, inspection type, risk classification, ZIP code, and year.

* I will first model inspection failure using month alone, then add the other predictors to determine whether seasonal differences remain.

* I will compare predicted failure probabilities across months to identify when restaurants are more likely to fail.

* The model will identify associations rather than prove that any factor causes inspection failure.

## 8. LLM disclaimer

_Whether and how you will use AI tools: the specific tool, its use, and your data protection methods. If you won't use any, say so._

* I will use AI tools such as Chat GPT to help troubleshoot error messages and for debugging r code.
* I will use publicly available government data so no private data will be shared with AI. 
