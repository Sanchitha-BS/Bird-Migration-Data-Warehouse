# Bird-Migration-Data-Warehouse


<br>

[![Snowflake](https://img.shields.io/badge/Snowflake-Cloud%20Warehouse-29B5E8?style=flat-square&logo=snowflake&logoColor=white)](https://snowflake.com)
[![dbt](https://img.shields.io/badge/dbt-Transformation%20Layer-FF694B?style=flat-square&logo=dbt&logoColor=white)](https://getdbt.com)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![SQL](https://img.shields.io/badge/SQL-Data%20Modeling-4479A1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Status](https://img.shields.io/badge/Status-Complete-1D9E75?style=flat-square)]()


## 1. What This Project Does

Bird migration produces enormous amounts of tracking data — GPS coordinates, weather readings, device signals, and species records — all arriving from different sources in different formats.

This project builds a **data warehouse** that:

- **Collects** raw migration tracking data from Excel and CSV sources
- **Cleans** it — removing duplicates, fixing data types, standardizing formats
- **Organizes** it into a structured model that makes analysis fast and reliable
- **Delivers** dashboards and SQL reports that answer specific ecological and conservation questions

The end result is a system where a researcher, analyst, or conservation officer can open a Power BI dashboard and instantly see patterns that would otherwise take weeks of manual spreadsheet work to find.

---

## 2. Why It Matters

| Problem | What This Project Solves |
|---|---|
| Raw tracking data is messy and multi-source | A staging layer standardizes everything into one clean format |
| Answering even simple questions requires complex joins | The star schema makes queries fast, simple, and consistent |
| No visibility into migration success or failure patterns | 7 dedicated analytics models surface answers directly |
| Data sits in silos — weather, location, species, device | All dimensions unified into one warehouse with clear relationships |
| Manual Excel analysis is slow and error-prone | Automated dbt pipeline rebuilds the entire model in minutes |

---

## 3. How the Data Flows

Below is the full journey — from raw files to a finished dashboard. Each layer has a specific job.

```
RAW DATA (Excel / CSV)
        │
        │  GPS tracking records, species info,
        │  weather readings, device logs
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  STAGE 1 — Staging
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  stg_bird_migration.sql

  • Column names standardized
  • Data types corrected (dates as dates, numbers as numbers)
  • Duplicates removed
  • Nulls handled
        │
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  STAGE 2 — Intermediate
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  int_bird_species.sql
  int_location.sql
  int_tracking_devices.sql

  • Related data grouped and pre-joined
  • Business logic applied (season classification, size categories)
  • IDs generated to link tables together
        │
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  STAGE 3 — Dimensional Model (Star Schema)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  5 Dimension tables + 1 Fact table

  • Data separated into "who, what, where, when, how"
  • Fact table stores every migration event
  • Dimensions store descriptive context
  • Everything linked by ID keys
        │
        ▼
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  STAGE 4 — Analytics Layer
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  7 analysis SQL models

  • Pre-built queries answering specific research questions
  • Ready to connect directly to Power BI
  • No complex SQL needed by end users
        │
        ▼
  POWER BI DASHBOARDS
  (Visual charts, maps, trend lines, KPIs)
```

---

## 4. Data Model — Star Schema

The warehouse uses a **star schema** — the industry standard for analytical data modeling. Think of it like a solar system: the **fact table** is the sun at the center, and the **dimension tables** are planets orbiting around it.

- The **fact table** records every single migration event — one row = one tracked migration
- The **dimension tables** provide context — who the bird is, where it went, what the weather was, which device tracked it, and when it happened

```
                      ┌────────────────────────┐
                      │      dim_location       │
                      │  id (PK)                │
                      │  latitude   · float     │
                      │  longitude  · float     │
                      │  region     · varchar   │
                      │  climate_zone · varchar │
                      └──────────┬─────────────┘
                                 │ location_id
                                 │
┌────────────────────┐  ┌────────┴──────────────────────┐  ┌────────────────────┐
│     dim_bird       │  │      fact_bird_migration       │  │    dim_weather      │
│  id (PK)           │  │                                │  │  id (PK)           │
│  species_name      ├──┤  migration_id  · int (PK)      ├──┤  temperature·float │
│  family            │  │  bird_id       · int (FK)      │  │  wind_speed · float│
│  size_category     │  │  location_id   · int (FK)      │  │  visibility·varchar│
│  conservation_     │  │  weather_id    · int (FK)      │  │  condition ·varchar│
│  status            │  │  date_id       · int (FK)      │  └────────────────────┘
└────────────────────┘  │  tracking_id   · int (FK)      │
                        │                                │  ┌────────────────────┐
                        │  distance      · float         │  │    dim_tracking     │
                        │  speed         · float         ├──┤  id (PK)           │
                        │  success_flag  · boolean       │  │  device_type       │
                        └──────────┬─────────────────────┘  │  accuracy_level    │
                                   │ date_id                 │  provider          │
                                   │                         └────────────────────┘
                        ┌──────────┴─────────────┐
                        │        dim_date          │
                        │  id (PK)                 │
                        │  full_date  · date        │
                        │  month      · int         │
                        │  year       · int         │
                        │  season     · varchar     │
                        └──────────────────────────┘
```

> **PK** = Primary Key (unique identifier for each row)
> **FK** = Foreign Key (links this table to another table)

**The grain of the fact table:** One row = one GPS-recorded migration event for one bird on one date.

---

## 5. What Each Table Contains

### `fact_bird_migration` — The Core Table
Every row represents one migration event captured by a tracking device.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `migration_id` | int | Unique ID for each migration event |
| `bird_id` | int | Which bird? → links to dim_bird |
| `location_id` | int | Where? → links to dim_location |
| `weather_id` | int | What conditions? → links to dim_weather |
| `date_id` | int | When? → links to dim_date |
| `tracking_id` | int | Which device? → links to dim_tracking |
| `distance` | float | Distance traveled in kilometers |
| `speed` | float | Average speed in km/h |
| `success_flag` | boolean | Did the bird complete migration? (True / False) |

---

### `dim_bird` — The Species Table
Describes every bird species tracked in the dataset.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `id` | int | Unique bird ID |
| `species_name` | varchar | e.g. Arctic Tern, European Swallow |
| `family` | varchar | Bird family classification |
| `size_category` | varchar | Small / Medium / Large |
| `conservation_status` | varchar | e.g. Least Concern, Vulnerable, Endangered |

---

### `dim_location` — The Geography Table
Stores origin and destination geography for each migration route.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `id` | int | Unique location ID |
| `latitude` | float | GPS latitude coordinate |
| `longitude` | float | GPS longitude coordinate |
| `region` | varchar | Geographic region name (e.g. Scandinavia, West Africa) |
| `climate_zone` | varchar | e.g. Tropical, Temperate, Arctic |

---

### `dim_date` — The Time Table
Breaks every date into meaningful attributes for time-based trend analysis.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `id` | int | Unique date ID |
| `full_date` | date | Complete date (YYYY-MM-DD) |
| `month` | int | Month number (1–12) |
| `year` | int | Four-digit year |
| `season` | varchar | Spring / Summer / Autumn / Winter |

---

### `dim_weather` — The Weather Table
Captures environmental conditions at the time and place of each migration event.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `id` | int | Unique weather record ID |
| `temperature` | float | Temperature in Celsius at time of event |
| `wind_speed` | float | Wind speed in km/h |
| `visibility` | varchar | Low / Moderate / High |
| `condition` | varchar | e.g. Clear, Rainy, Cloudy, Stormy |

---

### `dim_tracking` — The Device Table
Describes the GPS and tracking devices used to capture migration data.

| Column | Type | Plain-English Meaning |
|---|---|---|
| `id` | int | Unique device ID |
| `device_type` | varchar | Type of tracker (GPS tag, satellite, ring) |
| `accuracy_level` | varchar | How precise the readings are (Low / High) |
| `provider` | varchar | Organization that supplied the device |

---

## 6. Analytics — Questions This Project Answers

The analytics layer contains 7 pre-built SQL models. Each answers a specific research question and feeds directly into Power BI dashboards. A researcher can get answers without writing a single line of SQL.

| SQL Model | Research Question Answered |
|---|---|
| `migration_routes_analysis.sql` | Which corridors are most frequently used? Are any routes becoming overcrowded or abandoned over time? |
| `seasonal_migration_patterns.sql` | What time of year drives peak migration activity? How do seasonal windows differ by species and region? |
| `species_performance_comparison.sql` | Which species travel the farthest, fastest, and with the highest completion rates? |
| `migration_success_analysis.sql` | What conditions — weather, season, distance — most strongly predict a successful migration? |
| `food_supply_impacts.sql` | How do food availability conditions along migration routes influence behavior and timing? |
| `tracking_device_performance.sql` | Which devices have data gaps or accuracy issues? How reliable is tracking data by provider? |
| `weather_impact_on_migration.sql` | How do temperature, wind speed, and storms correlate with migration speed and success rates? |

---

## 7. Repository Structure

```
bird-migration-data-warehouse/
│
├── README.md                                ← You are here
│
├── data/
│   ├── BIRD_MIGRATION.xlsx                  ← Raw source data (original tracking records)
│   └── bird_migration_with_origin_destination.csv
│
├── models/
│   ├── staging/
│   │   └── stg_bird_migration.sql           ← Clean and standardize raw data
│   │
│   ├── intermediate/
│   │   ├── int_bird_species.sql             ← Pre-process species attributes
│   │   ├── int_location.sql                 ← Pre-process location data
│   │   └── int_tracking_devices.sql         ← Pre-process device records
│   │
│   ├── dimensions/
│   │   ├── dim_bird.sql                     ← Final species dimension
│   │   ├── dim_date.sql                     ← Final date dimension
│   │   ├── dim_location.sql                 ← Final location dimension
│   │   ├── dim_tracking.sql                 ← Final tracking device dimension
│   │   └── dim_weather.sql                  ← Final weather dimension
│   │
│   ├── facts/
│   │   └── fact_bird_migration.sql          ← Core fact table (one row per migration event)
│   │
│   └── analytics/
│       ├── food_supply_impacts.sql
│       ├── migration_routes_analysis.sql
│       ├── migration_success_analysis.sql
│       ├── seasonal_migration_patterns.sql
│       ├── species_performance_comparison.sql
│       ├── tracking_device_performance.sql
│       └── weather_impact_on_migration.sql
│
├── dbt/
│   ├── dbt_project.yml                      ← dbt project configuration
│   └── staging_source.yml                   ← Source table definitions
│
└── docs/
    ├── Bird_Migration_Report.docx            ← Full project report
    ├── Documentation.docx                    ← Technical documentation
    ├── Bird_Migration_Bus_Matrix.xlsx         ← Dimensional model bus matrix
    └── Project_Charter.pdf                   ← Project scope and objectives
```

---

## 8. Tech Stack

| Tool | Role in This Project | Why It Was Used |
|---|---|---|
| **Snowflake** | Cloud data warehouse — stores all tables | Scalable, cloud-native, handles 100K+ records efficiently |
| **dbt Core** | Transformation layer — runs all SQL models | Industry standard for managing data transformations with testing and version control |
| **Power BI** | Dashboards and visual reports | Connects natively to Snowflake; supports interactive filtering and drill-down |
| **SQL** | Core query language across all layers | Universal language for data transformation and analysis |
| **Excel / CSV** | Raw data source formats | Original tracking data arrived in these formats |
| **Git / GitHub** | Version control | Every change to every SQL model tracked with full history |

---

## 9. How to Run This Project

### Prerequisites
- A Snowflake account — free 30-day trial available at [snowflake.com](https://snowflake.com)
- Python 3.8 or newer
- dbt Core (installed in Step 2 below)

### Step-by-Step Setup

**Step 1 — Download this project**
```bash
git clone https://github.com/Sanchitha-BS/bird-migration-data-warehouse.git
cd bird-migration-data-warehouse
```

**Step 2 — Install dbt with Snowflake support**
```bash
pip install dbt-snowflake
```

**Step 3 — Connect dbt to your Snowflake account**

Create a file at `~/.dbt/profiles.yml` with your Snowflake credentials:
```yaml
bird_migration:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: your_account_id
      user: your_username
      password: your_password
      role: TRANSFORMER
      database: BIRD_MIGRATION_DB
      warehouse: COMPUTE_WH
      schema: DEV
```

**Step 4 — Load raw data into Snowflake**

Upload the files from the `data/` folder into a Snowflake schema named `RAW`.

**Step 5 — Run the pipeline in order**
```bash
dbt run --select staging          # Clean and standardize raw data
dbt run --select intermediate     # Pre-process and enrich
dbt run --select dimensions       # Build all five dimension tables
dbt run --select facts            # Build the fact table
dbt run --select analytics        # Build the 7 analytics models
```

**Step 6 — Run data quality tests**
```bash
dbt test
```

**Step 7 — Explore the data lineage map**
```bash
dbt docs generate
dbt docs serve
# Opens a visual map of how every table connects, in your browser
```

**Step 8 — Connect Power BI**

Open Power BI Desktop → Get Data → Snowflake → enter credentials → select tables from the analytics schema → build dashboards.

---

## 10. Key Results

- Processed and modeled **100,000+ bird migration tracking records** across multiple species, regions, and years
- Built a **5-dimension star schema** in Snowflake enabling sub-second analytical queries on the full dataset
- Developed **7 analytics models** covering routes, seasonality, species performance, weather impact, and device reliability
- Identified **seasonal migration windows** and peak corridor utilization patterns across climate zones
- Quantified the relationship between **wind speed, temperature, and migration success rates** by species
- Delivered **Power BI dashboards** that allow non-technical researchers to explore migration data without writing SQL

---

