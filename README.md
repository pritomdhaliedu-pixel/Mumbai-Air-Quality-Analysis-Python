# Mumbai Air Quality Analysis Using Python

## 1. About the Project

Air pollution is an important environmental issue, especially in large cities like Mumbai. In this project, I used Python to analyse Mumbai's air quality data from 2015 to 2023.

The main purpose of this project is to understand how air quality varied over the years and which pollutants were most prominent in the recorded observations.

## 2. Research Question

**How does air quality vary over time in Mumbai, and which pollutants are most prominent?**

## 3. Dataset Information

For this project, I used a CSV dataset containing daily air quality information for Mumbai.

- **Dataset name:** Mumbai Air Quality
- **Location:** Mumbai, Maharashtra, India
- **Time period:** 2015–2023
- **Total observations:** 2,884
- **Total columns:** 6
- **File format:** CSV

The dataset includes information such as date, city, number of monitoring stations, air quality category, AQI value and prominent pollutant.

### Data Source

The dataset is based on daily Air Quality Index (AQI) bulletins released by the Central Pollution Control Board (CPCB). The bulletins were compiled and processed by UrbanEmissions and published as a public dataset on Zenodo. The Mumbai CSV used in this project is a city-specific extract from the larger India-wide dataset.

- **Original dataset publication (Zenodo):** https://zenodo.org/records/11146316
- **CPCB daily AQI bulletins:** https://cpcb.nic.in/AQI_Bulletin.php
- **UrbanEmissions dataset and processing repository:** https://github.com/urbanemissionsinfo/AQI_bulletins

The dataset publication describes the source data as daily CPCB AQI bulletins and provides city-level AQI values, categories, monitoring-station counts and prominent pollutants.

## 4. Tools Used

I used the following tools and libraries to complete this project:

- **Python:** For performing the overall analysis.
- **Pandas:** For loading, organising, selecting and analysing the data.
- **NumPy:** For numerical calculations.
- **Jupyter Notebook:** For writing and running the Python code.

## 5. Five Key Findings

After analysing the dataset, I found the following:

1. **Average AQI:** The average AQI across all 2,884 observations was approximately 108.16, while the median was 91.
2. **Air quality categories:** Satisfactory was the most common category, accounting for 43.69% of observations. Moderate accounted for another 36.72%.
3. **Prominent pollutants:** PM10 was the most frequently recorded prominent pollutant in the dataset.
4. **Yearly AQI comparison:** The highest yearly average AQI was recorded in 2022, at 120.52. The lowest was recorded in 2016, at 93.84.
5. **Variation in AQI:** The AQI values ranged from 23 to 500, showing considerable variation in Mumbai's recorded air quality.

## 6. Python Concepts Used

During this project, I practised several basic Python programming concepts:

- Importing and inspecting a CSV dataset.
- Creating and using Python lists.
- Working with dictionaries.
- Creating NumPy arrays.
- Selecting specific columns and filtering observations.
- Calculating descriptive statistics.
- Grouping data using Pandas `groupby()`.
- Creating a function using `if`, `elif` and `else` statements.

## 7. Limitations of the Study

There are a few limitations to this project:

- The analysis focuses only on Mumbai, so the findings cannot represent the air quality of all Indian cities.
- The study depends on secondary data and the accuracy of the original source.
- The dataset does not provide detailed hourly or individual monitoring-station analysis.
- The analysis identifies patterns but does not explain the exact causes of changes in air quality.
- One difference was found between the original and calculated AQI categories for an observation with an AQI of 100. This was identified and explained in the notebook.

## 8. Conclusion

Through this project, I got an opportunity to understand how Python can be used to study a real environmental issue. By working with the Mumbai air quality dataset, I was able to practise data handling, filtering, statistical calculations and grouping.

The analysis gave me a better understanding of how AQI values and prominent pollutants varied in the recorded observations between 2015 and 2023. It also helped me understand how basic data analysis can be useful in studying environmental problems and public policy issues.

---

**Project:** Semester I Python Project  
**Subject Area:** Environment and Air Pollution  
**Tools:** Python, Pandas, NumPy and Jupyter Notebook
