# DOSM OT Calculator – Monthly Overtime Calculation Tool

A web-based overtime (OT) calculator developed as a personal project to help DOSM staff calculate and estimate their monthly overtime hours and payments.

The application provides a simple interface for recording daily working hours, calculating overtime, and generating monthly reports.

## Features

- **Monthly OT Calculation** – Calculate overtime based on a selected month and year.
- **Salary Input** – Enter monthly salary to calculate estimated hourly overtime rates.
- **Weekday OT Calculation** – Calculate overtime based on the configured weekday working-hour rules.
- **Weekend and Holiday OT** – Calculate overtime for weekends and designated holidays.
- **Flexible Time Input** – Supports two calculation modes: normal work arrival time and direct OT start time.
- **15-Minute Time Rounding** – Rounds arrival time up and departure time down to the nearest 15-minute interval.
- **Automatic Summary** – Displays total weekday and weekend/holiday OT hours and estimated payments.
- **PDF Report Generation** – Generate and download monthly overtime reports.
- **Print Support** – Print the monthly overtime report.
- **Local Data Storage** – Stores the monthly salary input in browser LocalStorage.

## Technology Stack

- HTML5
- CSS3
- JavaScript
- Browser LocalStorage
- jsPDF
- jsPDF-AutoTable

## How to Use

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Enter the monthly salary.
5. Select the month, year, and calculation mode.
6. Enter daily arrival and departure times.
7. Select the appropriate OT category.
8. Click **Kira OT** to calculate the monthly summary.
9. Download the report as PDF or print it.

## Calculation Overview

The application uses configured calculation rules:

- Normal weekdays: overtime starts 9 hours after the rounded arrival time.
- Weekends and designated holidays: overtime is calculated from rounded arrival time to rounded departure time.
- Arrival time is rounded up to the nearest 15 minutes.
- Departure time is rounded down to the nearest 15 minutes.

The estimated hourly rates are calculated using the salary-based formulas implemented in the application.

## Data Storage and Privacy

The application uses browser LocalStorage to retain the monthly salary input. Daily time entries are processed in the browser and are not automatically synchronized to a remote server.

Avoid entering confidential staff information into publicly accessible environments.

## Important Note

This project is intended as a calculation assistance tool. Its formulas and calculation rules should be verified against the applicable organizational overtime policies before being used for official claims.

It is not an official DOSM payroll or claim approval system.

## Project Purpose

This project demonstrates practical web development through the development of a tool designed to simplify a workplace calculation task.

It showcases front-end development, JavaScript logic, time calculations, browser-based data storage, and PDF report generation.

## Developer

**Mohammad Hisyam Sharipuddin**

Computer Science (Internet Computing) Graduate  
Universiti Sultan Zainal Abidin (UniSZA)

GitHub: https://github.com/mohdhisyam-dev
