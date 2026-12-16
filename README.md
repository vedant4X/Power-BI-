# Starbucks Nutrition & Global Store Analytics — Power BI Dashboard

An interactive Power BI report (`PBI.pbix`) analyzing beverage nutrition metrics and global store distribution.

## Overview

- **Report File:** `PBI.pbix`
- **Canvas Size:** `1920 × 1080` (Fit to Page)
- **Theme:** Custom Fluent 2 theme with Starbucks-inspired `#00754A` accents and a custom dashboard background template

## Data Model

The semantic model is organized into fact, dimension, and measure tables:

- **Fact Tables:**
  - `FactNutrition` — Beverage nutrition attributes (`Calories`, `Caffeine (mg)`, `Protein (g)`, etc.)
  - `FactStore` — Store-level records
- **Dimension Tables:**
  - `Beverage` (`BeverageCategory`, `BeverageName`)
  - `Preparation`
  - `Store`, `Location`, `Country`, `Ownership`
- **Measures & Helper Tables:**
  - `KPIs` (`Total Beverages`, `Avg Calories`, `Avg sugar`, `Avg Caffeine`)
  - `Unique Bev name`, `Relationships`, `START_HERE`

## Report Visuals (Page 1)

| Visual Type | Metric / Purpose | Breakdown / Field |
| --- | --- | --- |
| **KPI Cards** | `Total Beverages`, `Avg Calories`, `Avg sugar`, `Avg Caffeine` | Summary metrics |
| **Line Chart** | Sum of `Calories` | `BeverageCategory` |
| **Clustered Column Chart** | Max `Caffeine (mg)` | `BeverageCategory` |
| **Clustered Bar Chart** | `Avg Caffeine` | `BeverageCategory` |
| **Donut Chart** | `Total Beverages` | `BeverageCategory` |
| **Slicers** | Interactive filtering | `BeverageName`, `Protein (g)` |
| **Static Images** | Brand logo & Global Store Locations Map | Embedded report resources |

## Getting Started

1. Download or clone this repository:
   ```bash
   git clone https://github.com/vedant4X/Power-BI-.git
   ```
2. Open `PBI.pbix` in **Microsoft Power BI Desktop** (recommended: latest release).
3. Use the **Beverage Name** and **Protein (g)** slicers on **Page 1** to filter the KPIs and nutrition charts interactively.

## Repository Structure

```text
.
├── PBI.pbix      # Power BI Desktop report and embedded data model
└── README.md     # Project documentation
```
