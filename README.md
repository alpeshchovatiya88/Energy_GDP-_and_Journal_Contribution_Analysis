### Title: Energy, GDP, and Journal Contribution Analysis using Python
### Author: Alpesh Chovatiya

### Objectivet:
* Perform data manipulation and exploratory data analysis (EDA).  
* Analyze Energy data from the United Nations (2013).  
* Analyze GDP data from the World Bank (1960–2015).  
* Analyze Journal contribution data from Sciamgo Journal & Country Rank for Energy Engineering and Power Technology.  
      

### =Datasets used:
1) Energy data which is a list of indicators of energy supply and renewable electricity production from the United Nations for the year 2013.  
2) GDP data which is a csv containing countries' GDP from 1960 to 2015 from World Bank.  
3) Sciamgo Journal and Country Rank data for Energy Engineering and Power Technology which ranks countries based on their journal contributions in the aforementioned area.  


### Executive Summary / Key Highlights:
1) Data Preparation & Cleaning:  
  * Loaded Energy dataset from Excel, removed unnecessary columns, renamed countries, and converted energy supply to gigajoules.  
  * Loaded GDP dataset from CSV and standardized country names.  
  * Loaded Scimago Journal and Country Rank dataset from Excel.  
  * Merged all three datasets into a single dataframe based on country names for further analysis.   

2) Top GDP Analysis:   
  * Identified top 15 countries based on average GDP over the last 10 years. 
  * Calculated the GDP change over 10 years for the 6th largest average GDP country.  

3) Energy & Renewable Analysis:  
  * Calculated mean energy supply per capita across countries.  
  * Identified the country with the maximum % Renewable energy.  

4) Journal Citation Analysis:  
  * Created ‘citation ratio’ column (Self-Citations / Total Citations) and identified the country with the highest ratio.  

5) Population & Research Metrics:  
  * Estimated population using energy supply and per capita values; identified the third most populous country.  
  * Created citable docs per capita column and analyzed correlation with energy supply per capita.  

6) Categorical Analysis:  
  * Created ‘HighRenew’ column to categorize countries based on % Renewable relative to the median.  
  * Grouped countries by continent: calculated number of countries, sum, mean, and standard deviation of estimated populations.  
  * Binned % Renewable into 5 categories and analyzed the number of countries in each bin per continent.  

7) Presentation & Formatting:  
  * Converted population estimates to string format with thousand separators for clarity.  
