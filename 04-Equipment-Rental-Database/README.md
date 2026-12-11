# Equipment Rental Database — SQL Server Project

[← Main portfolio](../README.md)

## Project Overview

An academic relational database project modeling customer equipment rentals, historical agreed rates, and administrative workflows. The project is structured around **24 required SQL routines** for individual students.

## Table of Contents

1. [Core Database Design](#core-database-design)
2. [Routine Index](#routine-index)
3. [Data and Validation](#data-and-validation)
4. [How to Run](#how-to-run)
5. [Artifacts and Evidence](#artifacts-and-evidence)

## Core Database Design

The core design uses five tables:

| Table | Purpose |
|---|---|
| Customers | Customer names and locations |
| EquipmentCategories | Equipment classification |
| Equipment | Physical rentable items and current daily rates |
| Rentals | Rental dates, customer, and return status |
| RentalItems | Equipment on each rental and historical agreed daily rate |

Other project exercises add an equipment audit log, maintenance records in a second database, and separate synthetic customer/phone test tables.

## Routine Index

| Routine | SQL technique / objective |
|---|---|
| 01 | Create and populate relational tables; demonstrate constraints |
| 02 | Summarize rentals and agreed charges by customer |
| 03 | Find equipment never rented |
| 04 | Aggregate equipment counts and average current rates by category |
| 05 | Report overdue rentals |
| 06 | Identify repeat customers with GROUP BY and HAVING |
| 07 | Insert category, equipment, and rental together |
| 08 | Update current rates while preserving historical agreed rates |
| 09 | Summarize monthly rentals and agreed charges |
| 10 | Identify highest-earning equipment |
| 11 | Examine active sessions |
| 12 | Terminate a designated lab connection |
| 13 | Audit equipment INSERT, UPDATE, and DELETE operations |
| 14 | Create a parameterized rental-history stored procedure |
| 15 | Back up the lab database |
| 16 | Restore it under a different name |
| 17 | Configure restricted reporting access |
| 18 | Classify rental status with CASE |
| 19 | Use IF / ELSE IF / ELSE in a procedure |
| 20 | Analyze customer totals using a temporary table |
| 21 | Join maintenance and rental histories across databases |
| 22 | Demonstrate transaction COMMIT, ROLLBACK, TRY/CATCH, and THROW |
| 23 | Generate at least 10,000 synthetic customers using set-based SQL |
| 24 | Create related synthetic phone records and validate coverage |

## Data and Validation

The assignment uses a fixed reference date of **December 1, 2026** for overdue-rental demonstrations. Agreed charges are based on the historical item rate and the planned duration, with a minimum of one billable day.

The large synthetic-data routines use a **separate test table** to avoid altering the original customer records. Routine 24 is designed for at least 90% phone coverage; the proposed test uses 95%.

## How to Run

1. Use a dedicated lab SQL Server instance and SQL Server Management Studio.
2. Execute the initial setup script before any dependent routines.
3. Run scripts in numbered order unless a routine specifies different dependencies.
4. Verify outputs and intentional errors against the corresponding documentation.
5. Execute session-termination, backup/restore, and permission routines **only in your own lab environment**.

## Artifacts and Evidence

**Status:** The project guide is published. The actual numbered `Routine_01.sql`–`Routine_24.sql` files, execution screenshots, schema diagram, and submitted report are **not yet uploaded** to this repository.

When available, organize verified artifacts under `sql/`, `screenshots/`, and `documentation/`. Do not publish credentials, private connection details, or personally identifying information in screenshots.

*Academic work — project artifacts pending upload.*
