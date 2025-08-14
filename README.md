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
4) I'm in the assumption that gender has little to no impact on insurance costs.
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

5) Visualisations
  * Created visualizations to explore the relationships between:
      - Age and Charges
      - BMI and Charges
      - Smoking Status and Charges
      - Gender and Charges
      - Region and Charges
  * Used libraries like Matplotlib, Seaborn, and Plotly for visualizations.
  * Created a Jupyter Notebook for visualizations:
      jupyter_notebooks/visualisations.ipynb

## The rationale to map the business requirements to the Data Visualisations
* The visualizations were created to validate the business requirements and hypotheses by providing insights into how different factors affect insurance costs.
1) Smoker vs charges:
  - bar plot showing average charges for smokers vs non-smokers.
  - boxplot using seaborn to visualize the distribution of insurance charges based on smoking status.
  - correlation heat map using the smoker_yes numeric column to understand the impact of smoking on insurance charges.

2) Age vs charges:
  - plotly scatter plot to visualize the relationship between age and insurance charges for smokers and non-smokers
  - seaborn line plot to show average charges by age, differentiated by smoking status.

3) BMI vs charges:
  - using a scatter plot from matplotlib to visualize bmi vs charges
  - plotly scatter plot to visualize the relationship between bmi and insurance charges for smokers and non-smokers by age. ( I could not get a clear picture with just the bmi vs charges scatter plot, so I added age and smoking status to the mix)
  - Visualised the bmi impact by grouping BMI and using a basic bar plot to visualise as I Couldnt really figure out the pattern by scatter plot.

4) Region vs Charges:
  - using plotly boxplot, hued by smoker to show, smoking plays a really important role in the region vs charges.

5) Gender vs charges:
  - Used a basic pie to see the distribution of charges with respect to gender.
  - used a box and swarm plot to visualize the distribution of insurance charges by gender, differentiated by smoking status. It clearly shows that smoking status has a significant impact on insurance charges.

## Analysis techniques used
* data analysis methods used: 
  1) .describe(), .info(), and .shape methods to understand the dataset structure.
  2) df.corr() + heatmap : To understand relationships between numerical variables.
  3) groupby() : to calculate average charges by bmi, smoking status.

* the sequence and logic of analysis done:
  1) Used .shape, .info(), .describe() to understand the structure and contents of the dataset.
  2) Checked for nulls and duplicates. Handled outliers in charges using winsorization to reduce skewness.
  3) Applied one-hot encoding to the smoker column and created a derived smoker_yes column to use it for correlation analysis.
  4) created a bmi_category column to categorize BMI into underweight, normal, overweight, and obese for plotting.
  5) Used appropriate plotting techniques which I felt were suitable for the data and the insights I wanted to convey.

* AI tools/support tutorials used:
  1) Used ChatGPT to help with ideation,explore differnt plotting techniques suitable for my hypothesis, and guide BMI categorization
  2) Copilot assisted in drafting the README and suggesting code structure.
  3) Referred to LMS materials for accurate plotting syntax and selecting appropriate chart types.

## Ethical considerations
* Were there any data privacy, bias or fairness issues with the data? No, since its a public accessible dataset from Kaggle.
* How did you overcome any legal or societal issues? No.

## Unfixed Bugs
* Please mention unfixed bugs and why they were not fixed. This section should include shortcomings of the frameworks or technologies used. Although time can be a significant variable to consider, paucity of time and difficulty understanding implementation are not valid reasons to leave bugs unfixed.
* Did you recognise gaps in your knowledge, and how did you address them?
- I am still developing my understanding of how well to use feature enginerring to transform data to ensure better - visualisations.
- Also I still have to understand which plotting techniques are best suited for the data I'm handling.

* If applicable, include evidence of feedback received (from peers or instructors) and how it improved your approach or understanding.

## Development Roadmap
* I had not much challenges with setting up the project or environment. But for the dataset I chose, it was pretty much clean and I wasn't sure about feauture engineering, since there are plots which could be really done with the data as such. I approached Vasi who suggested Feature engireering could be done. 
* So I analysed the datset and realised i could do one-hot encoding on smoker to use for correlation which could not be done otherwise. ( keeping in mind smoking status is a very important factor in determining insurance costs)
* Handled the outliers in charges and bmi using winsorization to reduce skewness and improve the distribution of the data.
* Also I couldn't judge the impact of bmi on charges from the results of a scatterplot, so i did some research and grouped the bmi into categories to see if it makes any difference in the visualisation.

* What new skills or tools do you plan to learn next based on your project experience? 
- I would like to hone my technical skills, especially in feature engineering and data visualization techniques.
- Work how I could make better hypothesis, aligning them with different kinds of data.


## Main Data Analysis Libraries
* import pandas as pd  - to read from csv, write to csv and handle data from dataframe.
* Used below for feature engineering:
  from feature_engine.outliers import Winsorizer - to identify outliers
  from feature_engine.encoding import OneHotEncoder - to encode category column
  from sklearn.pipeline import Pipeline - to build a pipeline.
* used for plotting:  
  import matplotlib.pyplot as plt - for basic plotting.
  import seaborn as sns - for advanced statistical data visualization.
  import plotly.express as px - for interactive visualizations.


## Credits 

* I referred to code snippets and syntaxes from LMS also going through the concept of Feature Engine.
* I also used ChatGPT to help with ideation, explore different plotting techniques suitable for my hypothesis, and guide BMI categorization. 
* Copilot really helped a lot in drafting the README.

## Acknowledgements (optional)
* I would like to thank Vasi for his support and guidance through out the project.
* Mark and Niel for imparting and equipping us with the technical knowledge/techniques needed.