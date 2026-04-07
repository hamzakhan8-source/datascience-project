# Bird Observation Database System (Excel & Access)

## Overview
This project involves the design and implementation of a relational database system to manage and analyse bird observation data. The system integrates Microsoft Access for database management and Microsoft Excel for supplementary data analysis.

The goal was to transform raw observational data into a structured system that supports efficient data storage, querying, and reporting across multiple entities such as species, locations, and observers.

---

## System Design

### Database Structure
The database was designed using a relational model with the following core tables:

- **Species** – stores bird species and scientific names  
- **Observer** – stores individuals recording observations  
- **Location** – stores observation locations and habitats  
- **Observation** – central table linking all entities and recording observation details  

The **Observation** table acts as the primary fact table, using foreign keys to connect species, location, and observer data.

---

## Database Schema

The database follows a relational design where the Observation table acts as the central fact table, linking multiple dimension tables.

Relationships:
- One Species → Many Observations  
- One Location → Many Observations  
- One Observer → Many Observations  

This structure ensures data normalisation, reduces redundancy, and enables efficient querying across multiple entities.
<img width="978" height="823" alt="Screenshot 2026-04-07 234513" src="https://github.com/user-attachments/assets/e1ae2b18-1a95-4b34-832c-995f8b23f4b6" />



---

## Key Features

### Relational Data Modelling
- Designed a structured relational database with multiple linked tables  
- Applied data normalisation principles to minimise redundancy  
- Implemented primary and foreign keys to enforce relationships  

---

### User Interface (Forms)
- Developed interactive forms for:
  - Data entry  
  - Navigation using a switchboard system  
- Enabled user-friendly interaction without direct table manipulation  

---

### Querying & Data Analysis
- Created SQL queries to extract meaningful insights from the data  
- Implemented:
  - Aggregation using `SUM()`  
  - Filtering using `WHERE` clauses  
  - Grouping using `GROUP BY`  
- Combined multiple tables to analyse observations by species, location, and time  

---

### Reporting
- Generated structured reports for:
  - Species data  
  - Observation summaries  
  - Observer activity  
- Designed reports to present insights in a clear and organised format  

---

## Tools Used
- Microsoft Access (database design, queries, forms, reports)
- Microsoft Excel (data analysis, aggregation and visualisations)

---

