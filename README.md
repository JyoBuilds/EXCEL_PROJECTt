# EXCEL_PROJECT
# Spotify Music Analytics Dashboard (Excel)

## Project Overview
This project analyzes a Spotify Top 100 songs dataset using Microsoft Excel. The goal is to clean the data, perform analysis, and create visualizations to understand song characteristics, artist contributions, and music trends.

## Project Workflow

### 1. Data Cleaning
- Imported the Spotify dataset into Excel.
- Converted the data into an Excel Table.
- Removed duplicate records using the Song ID column.
- Checked for blank and null values.
- Corrected column data types using Power Query.
- Renamed columns for better readability.

### 2. Data Preparation
- Created a new column called `Duration_Minutes` by converting song duration from milliseconds into minutes.
- Created a `Danceability_Level` column using IF conditions.
- Categorized songs into High, Medium, and Low danceability levels.

### 3. Data Analysis
Used Excel formulas to calculate:
- Total number of songs.
- Total number of unique artists.
- Average danceability.
- Average energy.
- Average song duration.
- Highest and lowest danceability.
- Highest and lowest energy.
- Average and extreme tempo values.
- Longest and shortest song durations.
- Number of songs in each danceability category.

### 4. Data Visualization
Created PivotTables and PivotCharts to visualize the Spotify dataset:
- Top 10 Most Danceable Songs.
- Top 10 Longest Songs by Duration.
- Top 10 Artists by Number of Songs.
- Danceability Level Distribution.

Also created a separate Dashboard worksheet and added the project heading. Dashboard chart arrangement is the remaining step.

## Tools Used
- Microsoft Excel
- Power Query
- Excel Formulas
- PivotTables
- PivotCharts

## Dataset
Spotify Top 2018 Songs Dataset containing song details and audio features.

## Project Status
Data cleaning, preparation, analysis, and chart creation completed. Final dashboard arrangement is in progress.
