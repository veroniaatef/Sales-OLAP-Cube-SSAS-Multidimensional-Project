# Sales OLAP Cube – SSAS Multidimensional Project

 Project Overview
This project implements a Multidimensional OLAP Cube using SQL Server Analysis Services (SSAS).

The objective is to design and deploy a complete analytical model based on a prepared relational database (`sales_olap`), without implementing ETL processes.

The cube enables advanced analytical operations such as slicing, dicing, drill-down, perspectives, and multilingual translations.

 Technologies Used

- SQL Server
- SQL Server Analysis Services (SSAS) – Multidimensional Mode
- SQL Server Management Studio (SSMS)
- Visual Studio / SQL Server Data Tools (SSDT)


 Source Database
 
Database Name: `sales_olap`

Main Tables:
- Fact Sales
- TimeDim
- ProductDim
- CustomerDim
- ChannelDim
- SalesmanDim

Cube Design

Measure Group:
- Fact Sales

 Measures:
- Sales Amount
- Quantity

 Dimensions:
- Time Dimension
- Product Dimension
- Customer Dimension
- Channel Dimension
- Salesman Dimension

Implemented Hierarchies

Date Hierarchy
Year → Quarter

Geography Hierarchy
Country → City

Attribute relationships were defined to improve performance.

Translations 

Arabic (Egypt) translation implemented for:

- Cube name
- Measures
- Dimensions

Verified in Cube Browser.

Perspectives 

Perspective created:

Sales Analysis

Includes:
- Sales Amount
- Quantity
- Relevant dimensions only

This simplifies the user view for business analysis.

OLAP Operations Tested

- Browse measures and dimensions
- Drill-down (Year → Quarter)
- Slice (Filter by Country)
- Dice (Year + Product Category)
- Perspective switching
- Language switching (Arabic)
- Data validation against SQL source

 Data Validation

Cube totals were validated against SQL query

