# Carbon-Emission-Analysis

## Introduction
<img width="640" height="427" alt="image" src="https://github.com/user-attachments/assets/1c41be73-9e02-4d43-9d29-95b6340cca62" />

This report aims to analyze carbon emissions to examine the carbon footprint across various industries. We aim to identify sectors with the highest levels of emissions by analyzing them across countries and years, as well as to uncover trends.

## Data Overview
### Data Structure
The dataset consists of 4 tables containing information regarding carbon emissions generated during the production of goods.
<img width="687" height="487" alt="image" src="https://github.com/user-attachments/assets/34f1f326-b311-4eea-a833-948d25073c62" />

### Data Detail
#### Tables' columns description
Table 'product_emissions'  
Query
```sql
SELECT * FROM product_emissions
LIMIT 5;
```
Result:
|id|company_id|country_id|industry_group_id|year|product_name|weight_kg|carbon_footprint_pcf|upstream_percent_total_pcf|operations_percent_total_pcf|downstream_percent_total_pcf|
|--|----------|----------|-----------------|----|------------|---------|--------------------|--------------------------|----------------------------|----------------------------|
|10056-1-2014|82|28|2|2014|Frosted Flakes(R) Cereal|0.7485|2|57.50|30.00|12.50|
|10056-1-2015|82|28|15|2015|"Frosted Flakes, 23 oz, produced in Lancaster, PA (one carton)"|0.7485|2|57.50|30.00|12.50|
|10222-1-2013|83|28|8|2013|Office Chair|20.68|73|80.63|17.36|2.01|
|10261-1-2017|14|16|25|2017|Multifunction Printers|110.0|1488|30.65|5.51|63.84|
|10261-2-2017|14|16|25|2017|Multifunction Printers|110.0|1818|25.08|4.51|70.41|

Table 'industry_groups'  
Query
```sql
SELECT * FROM industry_groups
LIMIT 5;
```
Result:
|id|industry_group|
|--|--------------|
|1|"Consumer Durables, Household and Personal Products"|
|2|"Food, Beverage & Tobacco"|
|3|"Forest and Paper Products - Forestry, Timber, Pulp and Paper, Rubber"|
|4|"Mining - Iron, Aluminum, Other Metals"|
|5|"Pharmaceuticals, Biotechnology & Life Sciences"|

Table 'companies'  
Query
```sql
SELECT * FROM companies
LIMIT 5;
```
Result:
|id|company_name|
|--|------------|
|1|"Autodesk, Inc."|
|2|"Casio Computer Co., Ltd."|
|3|"Cisco Systems, Inc."|
|4|"CNX Coal Resources, LP"|
|5|"Coca-Cola Enterprises, Inc."|

Table 'countries'  
Query
```sql
SELECT * FROM countries
LIMIT 5;
```
Result:
|id|country_name|
|--|------------|
|1|Australia|
|2|Belgium|
|3|Brazil|
|4|Canada|
|5|Chile|

## Questions
1. Which products contribute the most to carbon emissions?  
Firstly, we check duplicated situation
```sql
SELECT 
 COUNT(id) AS 'Total observations',
 COUNT(DISTINCT product_name) AS 'Number of distinct product'
FROM product_emissions pe
```
Result:
|Total observations|Number of distinct product|
|------------------|--------------------------|
|1037|661|
Result shows that there're 661 distinct product among 1037 observations

Secondly, we'll find out which products contribute the most to carbon emissions base on average carbon footprint pcf of each product
```sql
SELECT product_name, ROUND(AVG (carbon_footprint_pcf),2) AS Avg_carbon_footprint_pcf
FROM product_emissions pe 
GROUP BY pe.product_name 
ORDER BY Avg_carbon_footprint_pcf DESC
LIMIT 10;
```
Result:
|product_name|Avg_carbon_footprint_pcf|
|------------|------------------------|
|Wind Turbine G128 5 Megawats|3718044.00|
|Wind Turbine G132 5 Megawats|3276187.00|
|Wind Turbine G114 2 Megawats|1532608.00|
|Wind Turbine G90 2 Megawats|1251625.00|
|Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.|191687.00|
|Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall|167000.00|
|TCDE|99075.00|
|Mercedes-Benz GLE (GLE 500 4MATIC)|91000.00|
|Mercedes-Benz S-Class (S 500)|85000.00|
|Mercedes-Benz SL (SL 350)|72000.00|

2. What are the industry groups of these products?
Query
```sql
SELECT pe.product_name, ROUND(AVG(pe.carbon_footprint_pcf),2) AS Avg_carbon_footprint_pcf, ig.industry_group 
FROM product_emissions pe
JOIN industry_groups ig ON ig.id = pe.industry_group_id 
GROUP BY pe.product_name 
ORDER BY ROUND(AVG(pe.carbon_footprint_pcf),2) DESC
LIMIT 10;
```
Result:
|product_name|Avg_carbon_footprint_pcf|industry_group|
|------------|------------------------|--------------|
|Wind Turbine G128 5 Megawats|3718044.00|Electrical Equipment and Machinery|
|Wind Turbine G132 5 Megawats|3276187.00|Electrical Equipment and Machinery|
|Wind Turbine G114 2 Megawats|1532608.00|Electrical Equipment and Machinery|
|Wind Turbine G90 2 Megawats|1251625.00|Electrical Equipment and Machinery|
|Land Cruiser Prado. FJ Cruiser. Dyna trucks. Toyoace.IMV def unit.|191687.00|Automobiles & Components|
|Retaining wall structure with a main wall (sheet pile): 136 tonnes of steel sheet piles and 4 tonnes of tierods per 100 meter wall|167000.00|Materials|
|TCDE|99075.00|Materials|
|Mercedes-Benz GLE (GLE 500 4MATIC)|91000.00|Automobiles & Components|
|Mercedes-Benz S-Class (S 500)|85000.00|Automobiles & Components|
|Mercedes-Benz SL (SL 350)|72000.00|Automobiles & Components|
The products with the highest levels of carbon emissions are typically associated with heavy industry.

3. What are the industries with the highest contribution to carbon emissions?
Query:
```sql
SELECT ig.industry_group, ROUND(SUM(pe.carbon_footprint_pcf),2) AS total_pcf
FROM product_emissions pe
JOIN industry_groups ig ON pe.industry_group_id = ig.id 
GROUP BY ig.industry_group 
ORDER BY total_pcf DESC 
LIMIT 10;
```
Result:
|industry_group|total_pcf|
|--------------|---------|
|Electrical Equipment and Machinery|9801558.00|
|Automobiles & Components|2582264.00|
|Materials|577595.00|
|Technology Hardware & Equipment|363776.00|
|Capital Goods|258712.00|
|"Food, Beverage & Tobacco"|111131.00|
|"Pharmaceuticals, Biotechnology & Life Sciences"|72486.00|
|Chemicals|62369.00|
|Software & Services|46544.00|
|Media|23017.00|

6. What is the trend of carbon footprints (PCFs) over the years?
Query:
```sql
SELECT year, ROUND(SUM(carbon_footprint_pcf),2) AS total_pcf
FROM product_emissions pe
GROUP BY year
ORDER BY year;
```
Result:
|year|total_pcf|
|----|---------|
|2013|503857.00|
|2014|624226.00|
|2015|10840415.00|
|2016|1640182.00|
|2017|340271.00|

7. Which industry groups has demonstrated the most notable decrease in carbon footprints (PCFs) over time?


