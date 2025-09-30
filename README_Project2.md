# **Global Socioeconomic and Health Analysis: Exploring the Link Between Wealth and Longevity**

## **❓ Problem Statement**

The core objective of this project is to conduct an Exploratory Data Analysis (EDA) to investigate the relationship between a country's economic prosperity, quantified by Gross National Income (GNI) per capita, and the health and well-being of its population, measured by Life Expectancy. This analysis aims to identify potential correlations, disparities, and long-term trends across nations.

## **💡 Executive Summary**

### **Project Overview and Process**

This project began with the acquisition of three global, long-form time-series datasets covering Gross National Income (GNI) per capita, Life Expectancy, and Population for numerous countries. To ensure data quality and enable reliable cross-dataset analysis, the raw data underwent crucial cleaning and normalization.

**Our Solution Process Focused on Data Integrity:**

1. **Data Normalization (k/M Conversion):** Population figures in the raw data presented a mixed format, utilizing abbreviations like 'k' (thousands) and 'M' (millions). A primary cleaning step involved converting these text-based units into **consistent, precise numerical values** (e.g., '1.2M' became 1000000\) to allow for accurate aggregation and analysis.  
2. **Missing Value Handling:** We carefully managed null values across the datasets, employing strategies such as removing rows with significant missing data or using linear interpolation where appropriate to preserve the integrity of the time-series trends.  
3. **Data Preparation:** The cleaned and normalized datasets were then successfully reshaped from a wide format (years as columns) into a tidy, long format and merged on the common keys of country and year to create one robust analytical dataset for visualization.

### **Key Findings and Insights**

The Exploratory Data Analysis (EDA) strongly confirmed a fundamental and consistent positive correlation: **countries with a higher GNI per capita consistently exhibit a higher Life Expectancy.** This relationship demonstrates the powerful link between national wealth and public health outcomes.

Here are some key statistics highlighted by the analysis (focused on the most recent available data, circa 2025 projections):

* **Significant Longevity Gap:** The analysis revealed a profound disparity. The countries achieving the highest Life Expectancy figures reach approximately **84 years**. In stark contrast, the countries with the lowest Life Expectancy average around **54 years**—illustrating a staggering **30-year difference** in expected lifespan that is directly correlated with lower GNI.  
* **The Bottom Five:** A focused visualization on the countries with the **least GNI per capita** (the bottom 5\) highlighted a stark reality: these nations possess GNI per capita values often below $1,500 and simultaneously record Life Expectancy below **60 years**. This visual evidence confirms that economic capacity is a major determinant of public health resource availability.

### **Conclusion and Recommendations**

The primary conclusion is that there is a profound connection between economic strength and longevity, with GNI per capita serving as a reliable proxy for national well-being. To further this research and inform policy, future work is recommended in two main areas:

1. **Modeling:** Employing time-series modeling to forecast future Life Expectancy based on projected GNI growth and population shifts.  
2. **Holistic Regression:** Incorporating additional socioeconomic indicators such as education spending, healthcare access rates, and sanitation levels to build a multi-variable regression model that offers a more comprehensive view of the factors driving global longevity.

## **📂 File Directory**

| Filepath | Description |
| :---- | :---- |
| README.md | Provides the project overview, problem statement, executive summary, and file structure (this file). |
| BoAyoob.ipynb | The main Jupyter notebook containing all data loading, cleaning, EDA, statistical analysis, and generated visualizations. **Start here to replicate the analysis.** |
| gni\_per\_cap\_atlas\_method\_con2021.csv | Raw data file containing Gross National Income (GNI) per capita. |
| life\_expectancy.csv | Raw data file containing Life Expectancy figures. |
| population.csv | Raw data file containing country population figures. |
| image\_073ce9.png | Visualization output 1 (e.g., Correlation between GNI and Life Expectancy). |
| image\_073d07.png | Visualization output 2 (e.g., Comparison of Bottom 5 Countries). |

## **📊 Data & Data Dictionary**

### **Data Source**

All datasets (gni\_per\_cap\_atlas\_method\_con2021.csv, life\_expectancy.csv, population.csv) were sourced from **Gapminder/Our World in Data**, compiled from various international organizations including the World Bank and UN.

### **Final Merged Data Dictionary**

The analysis relies on a final dataset merged from the three raw files. The key features used in the cleaned and long-format data are:

| Feature Name | Data Type | Description |
| :---- | :---- | :---- |
| **country** | object (string) | The name of the country. |
| **year** | int64 | The year of the measurement (ranging from 1800 to 2025). |
| **GNI\_per\_capita** | float64 | Gross National Income per capita (Atlas method, constant 2021 USD). |
| **LifeExpectancy** | float64 | Average life expectancy at birth in years. |
| **Population** | int64 | The total population count for the given country and year (fully numerical after k/M normalization). |

