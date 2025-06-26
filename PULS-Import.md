# PULS Data Import Documentation

Welcome to the **PULS Data Import Guide**. This documentation explains how to import data into PULS, including accepted file formats, required fields, and important notes for each import type.

---

## Table of Contents

- [General Notes](##general-notes)  
- [Supported Import Types](##supported-import-types)  
  - [1. Regnbetingede udløb - Stamdata](###1-regnbetingede-udløb---stamdata)  
  - [2. Catchments](###2-kloakoplande)  
  - [3. Udledning](###3-Udledning)
    - [3.1. Regnbetingede udløb](####3.1-regnbetingede-udløb)
    - [3.2. Renseanlæg](####3.2-renseanlæg)
    - [3.3. Akvakulturanlæg](####3.3-akvakulturanlæg)
  - [4. Klassifikation (EEA)](###4-klassifikation-(eea))
- [Successful Upload Confirmation](##susccessful-upload-confirmation)  
- [Common Upload Errors and Their Causes](##common-upload-errors-and-their-causes)  
---

## General Notes

- All import files **must** be in **Excel (.XLSX)** format.  
- Sheet names must exactly match the expected names in the system.  
- Each import supports validation before saving data to the database.  
- After a successful import, certain data (e.g., DIST database) may automatically sync within 1–2 minutes.  
- Visit `https://puls.{env}.miljoeportal.dk/import` to access the data import interface and download valid Excel templates for each import type.

![image](https://github.com/user-attachments/assets/a4cf592b-de5f-48ff-9cac-43c050b720b8)

---

## Supported Import Types

### 1. Regnbetingede udløb - Stamdata
- Summary:  Rainwater overflows include all stormwater discharges into streams, lakes, and the sea from drainage systems, excluding discharges via wastewater treatment plants. The runoff primarily comes from roofs, roads, paths, squares, and similar paved surfaces.
- Import Page: `/import/outfalls`  
- Accepted File Format:`.xlsx`  
- Required Sheet Name: `Regnbetingede udløb`  

#### Required Columns

The Excel file **must** contain the following columns for a successful import of Outfall data. 

| Column Name                                   | Type     | Required? |  
|-----------------------------------------------|----------|-----------|  
| `ID`                                          | GUID     | No        |  
| `Navn`                                        | string     | Yes       |  
| `UTM Zone`                                    | string   | Yes       |  
| `UTM X`                                       | Number   | Yes       |  
| `UTM Y`                                       | Number   | Yes       |  
| `Vandområde`                                  | string     | Yes       |  
| `Ejer`                                        | string     | Yes       |  
| `Myndighed`                                   | string     | Yes       |  
| `Bygværkstype`                                | enum     | Yes       |  
| `Nedstrøms punktkilde`                        | string     | Yes       |  
| `Rensning`                                    | Text     | Yes       |  
| `Idriftsat`                                   | Date (dd-mm-yyy)     | Yes       |  
| `Nedlagt`                                     | Date  (dd-mm-yyy)    | Yes       |  
| `Afledningskapacitet`                         | Number   | Yes       |  
| `Sparebassin, volumen`                        | Number   | Yes       |  
| `Sparebassin, overløbshyppighed`              | Number   | Yes       |  
| `Forsinkelsesbassin, volumen`                 | Number   | Yes       |  
| `Forsinkelsesbassin, overfyldningshyppighed` | Number   | Yes       |  
| `Forsinkelsesbassin, afløb`                   | Number     | Yes       |  
| `Bemærkninger`                                | string     | No        |  
---
### 2. Kloakoplande
- Summary: Rainwater overflows include all stormwater discharges into streams, lakes, and the sea from drainage systems, excluding discharges via wastewater treatment plants. The runoff primarily comes from roofs, roads, paths, squares, and similar paved surfaces, known as impervious areas.
- Import Page: `/import/catchments`  
- Accepted File Format:`.xlsx`  
- Required Sheet Name: `Kloakoplande`  
#### Required Columns
| Column Name                  | Type    | Required? |
|-----------------------------|---------|-----------|
| `ID`                        | GUID    |No   |
| `Navn`                      | String    | No      |
| `Hovedopland`               | String    | Yes       |
| `Kloakeringstype`           | Enum    | Yes       |
| `Punktkilde, spildevand`    | GUID    | No         |
| `Punktkilde, regnvand`      | GUID    | No        |
| `Spildevandsflow`           | Number (L/s)  | Yes   |
| `Indsivningsflow`           | Number (L/s) | Yes   |
| `Total areal`               | Number (ha) | Yes   |
| `Befæstet areal`            | Number (ha)  | Yes   |
| `Reduceret areal`           | Number (ha) | Yes   |
---
### 3. Udledning
- Summary: Discharge: Annual water volumes and annual load reports for nutrients and organic matter. For stormwater outfalls, the owner or authority can use bulk upload to report annual summaries up until the reporting deadline set by the Danish Environmental Protection Agency. For wastewater treatment plants and aquaculture, bulk upload can be used to submit the final annual reports.
- Import Page: `/import/discharges`  
- Accepted File Format:`.xlsx`  
#### 3.1 Regnbetingede udløb
- Required Sheet Name: `Udledning`  or `Udledning (normalår)`
- Required Columns: 

| Column Name         | Type           | Required? |
|---------------------|----------------|-----------|
| `Punktkilde ID`     | GUID           | Yes       |
| `Navn`              | String           | No       |
| `Bygværkstype`      | Enum   | No      |
| `År`                | Year  | Yes       |
| `Metode`            | Enum  | Yes       |
| `Regnserie`         | String  | Yes       |
| `Nedbør`            | Number (mm)    | No       |
| `Vandmængde`        | Number (m³)    | Yes       |
| `Antal overløb`     | Number         | No       |
| `COD`               | Number (kg)    | Yes       |
| `BI-5`              | Number (kg)    | Yes       |
| `Total-N`           | Number (kg)    | Yes       |
| `Total-P`           | Number (kg)    | Yes       |
| `Bemærkninger`      | String           | No        |

#### 3.2 Renseanlæg
- Required Sheet Name: `Udledning`  
- Required Columns: 

| Column Name         | Type                  | Required? |
|---------------------|-----------------------|-----------|
| `Punktkilde ID`     | GUID                  | Yes       |
| `Navn`              | String                  | Yes       |
| `Udledningstype`    | Enum         | Yes       |
| `År`                | Year         | Yes       |
| `Metode`            | Enum           | Yes       |
| `Vandmængde`        | Number (m³)           | Yes       |
| `COD`               | Number (kg)           | Yes       |
| `BI-5`              | Number (kg)           | Yes       |
| `Total-N`           | Number (kg)           | Yes       |
| `Total-P`           | Number (kg)           | Yes       |
| `Bemærkninger`      | Text                  | No        |

#### 3.3 Akvakulturanlæg
- Required Sheet Name: `Udledning`  
- Required Columns: 

| Column Name         | Type                  | Required? |
|---------------------|-----------------------|-----------|
| `Punktkilde ID`     | GUID                  | Yes       |
| `Navn`              | Text                  | Yes       |
| `Udledningstype`    | Enum / Number         | Yes       |
| `År`                | Year (Number)         | Yes       |
| `Metode`            | Text / Enum           | Yes       |
| `Vandmængde`        | Number (m³)           | Yes       |
| `COD`               | Number (kg)           | Yes       |
| `BI-5`              | Number (kg)           | Yes       |
| `Total-N`           | Number (kg)           | Yes       |
| `Total-P`           | Number (kg)           | Yes       |
| `Bemærkninger`      | Text                  | No        |

### 4. Klassifikation (EEA)
- Summary: The Danish Environmental Protection Agency reports bathing water data to the EU, after which the European Environment Agency (EEA) calculates the classification for bathing water stations and publishes a report on bathing water quality for EU member states.
- Import Page: `/import/eea-classification`  
- Accepted File Format:`.xlsx`  
- Required Sheet Name: `Kloakoplande`  
#### Required Columns
| Column Name      | Type              | Required? |
|------------------|-------------------|-----------|
| `ID`             | GUID              | Yes       |
| `DKBW`           | Text / Code       | Yes       |
| `År`             | Year (Number)     | Yes       |
| `Klassifikation` | Enum / Number     | Yes       |
| `Bemærkninger`   | Text              | No        |
---


## Successful Upload Confirmation

Upon a successful import, you will see a confirmation message such as:

> **Filen er blevet behandlet og 2 linjer blev importeret. 0 optage blev tilføjet, 2 optage blev opdateret, og 0 optage blev fjernet.**

This message confirms that the file was processed successfully and provides a summary of how many records were:
* Added
* Updated
* Removed  (only applicable for the Klassifikation (EEA) import type)

For example: 

![image](https://github.com/user-attachments/assets/4305acbd-5065-42da-b8cf-c342be66c017)

---
### Common Upload Errors and Their Causes

PULS enforces strict validation during import. Below are common error messages you may encounter and their explanations:

| Error Message                                                                                                                       | Cause / Meaning                                                  |  
|-------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|  
| `Kolonnen findes ikke`                                                                                                              | A required column is missing from the uploaded Excel file       |  
| `Værdien i kolonnen '{{columnName}}' er ikke gyldig. Nuværende værdi er '{{columnValue}}'`                                          | A required field is empty or contains invalid data               |  
| `Der findes en eller flere stationer med samme stations id`                                                                        | Duplicate Station IDs detected in one or more rows              |  
| `Entiteten findes ikke`                                                                                                             | Referenced ID does not exist in the database                     |  
| `Værdien i kolonnen '{{columnName}}' skal være større end eller lig med 0. Nuværende værdi er '{{columnValue}}'`                   | Value must be zero or greater (e.g., volume, capacity)          |  
| `Værdien i kolonnen '{{columnName}}' skal være et tal. Nuværende værdi er '{{columnValue}}'`                                        | Value must be numeric                                           |  
| `Handlingen er ikke tilladt på en slettet entitet`                                                                                | Action attempted on a deleted entity (not permitted)            |  
| `Værdien i kolonnen '{{columnName}}' er ikke en gyldig dato, formatet skal være 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'. Nuværende værdi er '{{columnValue}}'` | The ID is not in a valid GUID format                            |  
| `Klassifikationstypen er ugyldig`                                                                                                   | The classification type is invalid or not recognized             |  
| `Året skal være mindre end eller lig med det nuværende år`                                                                          | The year must be less than or equal to the current year          |  
| `Ugyldigt arknavn`                                                                                                                 | The sheet name does not match the expected name                  |  

For example: 

![image](https://github.com/user-attachments/assets/66498ccc-9d07-4f92-8aaa-eeea7a5c8fcf)
