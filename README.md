# Project Healthcare Insurance Cost Analysis

Create data visualizations to understand how factors like age, BMI, and smoking status impact pricing of health insurance charges. The goal is to identify major cost driving factors and validate business hypothesis.     

# ![CI logo](https://codeinstitute.s3.amazonaws.com/fullstack/ci_logo_small.png)


## Dataset Content
* The dataset is "insurance.csv" taken from Kaggle and contains information about individuals' health insurance costs. 
It has the following columns:
  - age
  - sex (male/female)
  - bmi (Body Mass Index)
  - children 
  - smoker (yes/no)
  - region (geographical region)
  - charges (medical costs billed by health insurance)
   

## Business Requirements
* Identify data-driven factors influencing individual insurance costs.


## Hypothesis and how to validate?
1) Smokers pay higher insurance costs than non-smokers.
2) Higher BMI leads to higher insurance costs.
3) Age is a important factor in determining insurance costs. 
4) I'm in the assumption that number of children has little to no impact on insurance costs.
5) Region does not significantly affect insurance charges.

## Project Plan
1) Project Setup
 * Create a GitHub repository for the project.
 * Create a project board to track tasks and progress.
 * Set up a virtual environment and installed necessary libraries/packages. (make sure its added to .ignore file)
 * Create the project folder structure:
   - dataset/raw_data
   - dataset/clean_data
   - jupyter_notebooks:
      - ETL.ipynb
      - visualisations.ipynb

2) Data Extraction

  * Load the raw dataset from:
      dataset/raw_data/insurance.csv
      ** initially downloaded from Kaggle.

  * Use pandas to import and preview the data.

3) Data Transformation/Cleaning

  * Verifed that the dataset contains:
      - No missing values
      - Only one duplicate (identified and removed)
      - Appropriate data types for all columns
      - Reset the index to standardize the structure
  * Performed a basic inspection of the data to understand its structure and content.
      - .shape, .info() to understand structure
      - .describe() to summarize numerical columns
      - Confirmed the cardinality of categorical columns
  * Applied Feature Engineering:
      - Converted Smoker column to numerical values using one-hot encoding.
      - used Winsorization to handle outliers in numerical columns (charges, bmi).

4) Load
  * Save the cleaned dataset to:
      dataset/clean_data/insurance_cleaned.csv
      ** This will be used for further analysis and visualizations.

## The rationale to map the business requirements to the Data Visualisations
* List your business requirements and a rationale to map them to the Data Visualisations

## Analysis techniques used
* List the data analysis methods used and explain limitations or alternative approaches.
* How did you structure the data analysis techniques. Justify your response.
* Did the data limit you, and did you use an alternative approach to meet these challenges?
* How did you use generative AI tools to help with ideation, design thinking and code optimisation?

## Ethical considerations
* Were there any data privacy, bias or fairness issues with the data?
* How did you overcome any legal or societal issues?

## Unfixed Bugs
* Please mention unfixed bugs and why they were not fixed. This section should include shortcomings of the frameworks or technologies used. Although time can be a significant variable to consider, paucity of time and difficulty understanding implementation are not valid reasons to leave bugs unfixed.
* Did you recognise gaps in your knowledge, and how did you address them?
* If applicable, include evidence of feedback received (from peers or instructors) and how it improved your approach or understanding.

## Development Roadmap
* What challenges did you face, and what strategies were used to overcome these challenges?
* What new skills or tools do you plan to learn next based on your project experience? 

## Main Data Analysis Libraries
* Here you should list the libraries you used in the project and provide an example(s) of how you used these libraries.


## Credits 

* In this section, you need to reference where you got your content, media and extra help from. It is common practice to use code from other repositories and tutorials, however, it is important to be very specific about these sources to avoid plagiarism. 
* You can break the credits section up into Content and Media, depending on what you have included in your project. 

### Content 

- The text for the Home page was taken from Wikipedia Article A
- Instructions on how to implement form validation on the Sign-Up page was taken from [Specific YouTube Tutorial](https://www.youtube.com/)
- The icons in the footer were taken from [Font Awesome](https://fontawesome.com/)

### Media

- The photos used on the home and sign-up page are from This Open-Source site
- The images used for the gallery page were taken from this other open-source site



## Acknowledgements (optional)
* Thank the people who provided support through this project.