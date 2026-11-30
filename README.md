# Multi-region Climate Data ETL Pipeline & Relational Database

A normalized MySQL relational database and automated SQL ETL (EXTRACT, TRANSFORM, LOAD) pipeline that processes 49,765 historical climate records across the U.S.

## Key Features
* 7-table Schema
* Automated ETL & Data Cleansing
* SQL Querying - 'GROUP BY', 'MIN', 'MAX', ORDER BY'

## Dataset
* Total Records: 49,765 rows
* Precipitation Records: 48,517
* Air Temperature Records: 6,544 rows
* Weather Event Classification: 1,314 rows
* Weather Stations: 206 stations

## Snippet of Scripts
* Loading Script 
<img width="700" height="900" alt="1795579402754" src="https://github.com/user-attachments/assets/0e36ca53-fdcb-4fa8-b4d9-21dd66083821" />


* Table Creation Script
<img width="700" height="900" alt="1795579501279" src="https://github.com/user-attachments/assets/ffa1a3c4-3017-4f9c-8a89-cee0c4427bfe" />

## Sample Output
* Query: select 'rawClimateData' AS tableName, count(*) as rowCount from rawClimateData union all select 'weatherStations', count(*) from weatherStations union all select 'weatherTypes', count(*) from weatherTypes union all select 'wind', count(*) from wind union all select 'airTemp', count(*) from airTemp union all select 'precip', count(*) from precip union all select 'weather', count(*) from weather;
<img width="243" height="191" alt="image" src="https://github.com/user-attachments/assets/15243a82-d207-4114-ba11-661a67457bfb" />

* Query: select stationName, date, max(maxTemp) as hottestTemp from rawClimateData group by date order by hottestTemp desc limit 3; 
<img width="488" height="153" alt="image" src="https://github.com/user-attachments/assets/e95b2e88-2423-4455-b935-eb2b076bbe30" />
