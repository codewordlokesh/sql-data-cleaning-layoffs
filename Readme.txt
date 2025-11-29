🧹 SQL Data Cleaning Project — Tech Layoffs Dataset
By: Lokesh Gunasekaran
📌 Overview

This project demonstrates a complete end-to-end data cleaning workflow using SQL.
The dataset contains tech layoffs across the world from 2020–2023.

The goal is to convert raw, inconsistent data into a clean, analysis-ready version using SQL best practices.

🧰 Tech Stack

MySQL 8.0

MySQL Workbench

SQL Window Functions

CTEs, Joins, String Functions, Date Functions

📂 Dataset Information

Columns include:

company

location

industry

total_laid_off

percentage_laid_off

date

stage

country

funds_raised_millions

🔧 Data Cleaning Steps
1️⃣ Create Staging Table
CREATE TABLE layoffs_staging LIKE layoffs;
INSERT INTO layoffs_staging SELECT * FROM layoffs;

2️⃣ Identify & Remove Duplicates
WITH duplicate_cte AS (
SELECT *, ROW_NUMBER() OVER (
    PARTITION BY company, location, industry, total_laid_off, percentage_laid_off,
    `date`, stage, country, funds_raised_millions
) AS row_num
FROM layoffs_staging
)
DELETE FROM layoffs_staging2 WHERE row_num > 1;

3️⃣ Standardize Text Fields

Trim spaces

Format industries

Clean country values

4️⃣ Convert Date Strings to Date Format
UPDATE layoffs_staging2
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y');
ALTER TABLE layoffs_staging2 MODIFY COLUMN `date` DATE;

5️⃣ Handle NULL Values

Replace empty strings

Fill missing industries using a self-join

Remove rows with no useful info

6️⃣ Export Final Cleaned Data

Used Table Data Export Wizard in MySQL Workbench to export as CSV.

📊 Result

A clean dataset ready for:

EDA

Visualization

SQL analysis

Power BI dashboards