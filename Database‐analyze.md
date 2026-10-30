# Database design
 
> This page gathers the database design work for every ticket: data analysis, conceptual, logical and physical data models, data dictionary and decisions.
 
---
 
## Table of contents
 
- [Shared conventions](#shared-conventions)
- [Import countries](#import-countries)
  - [Data analysis](#data-analysis)
  - [Conceptual data model (MCD)](#conceptual-data-model-mcd)
  - [Logical data model (MLD-R)](#logical-data-model-mld-r)
  - [Physical data model (MPD)](#physical-data-model-mpd)
  - [Data dictionary](#data-dictionary)
- [Design add indicator values](#design-add-indicator-values)
  - [Business rules used](#1-business-rules-used)
  - [Conceptual data model (MCD)](#2-mcd-conceptual-model)
  - [Logical data model (MLD)](#3-mld-relational-model)
  - [Normal forms](#4-normal-forms)
  - [DDL SQL Script](#5-ddl-sql-script)
---
 
## Shared conventions
 
These rules apply to every ticket.
 
| Topic | Convention |
|---|---|
| DBMS | PostgreSQL 18, database created with SQL scripts versioned in the repository |
| Modelling method | MERISE: MCD -> MLD-R -> MPD, designed with Looping |
| MCD naming | French business vocabulary; entities in uppercase and singular; properties in lowercase; relationships as verbs in the infinitive |
| MLD-R / MPD naming | English, lowercase, words separated by `_`, tables in plural with the `t_` prefix |
| Proof | Every size, type and constraint is justified by a measured value (SQL query) or a business rule |
| Secrets | No API key or password in the wiki, in scripts or in screenshots |
 
---
 
## Import countries
 
> **Ticket:** _[link to the ticket](https://github.com/David-konate/planet-pulse/issues/7#issue-5677622718)_ · **Author:** _Frank-readresolve_ · **Last update:** 2 October 2026
 
### Data analysis
 
Before designing the model, the 254 countries returned by the REST Countries API were loaded into a raw staging table in PostgreSQL, then analysed with SQL queries.

  
**Results (254 countries, 13 October 2026)**
 
| # | Question | Result | Design decision |
|---|---|---|---|
| Q1 | Missing values per column | 4 countries without ISO code nor flag (Abkhazia, Northern Cyprus, Somaliland, South Ossetia); 5 without subregion (Antarctica, Bouvet Island, French Southern and Antarctic Lands, Heard Island and McDonald Islands, South Georgia); no other missing value | `NOT NULL` on every column |
| Q2 | Duplicate ISO codes | None among the countries that have a code | ISO alpha-2 code as identifier |
| Q2b | Duplicate country names | None | `UNIQUE` on the country name |
| Q3 | Distinct regions and subregions | 6 regions, 24 subregions for 254 countries | Many repetitions for few values -> separate entities |
| Q4 | Maximum text lengths | Name: 44 - code: 2 - flag URL: 45 - region: 9 - subregion: 25 | Column sizes (measured value + margin) |
| Q5 | Smallest area | 0.44 km² (Vatican City); 3 areas have decimals | Decimal type for the area |
| Q6 | Does a subregion always give the same region? | Yes, no conflict on the 254 countries | Functional dependency subregion -> region |
| Q7 | Countries kept | 245 kept, 9 excluded | Expected number of rows in `t_countries` |
| Q8 | Population range | Max: 1,429,404,000 (India) | Fits in a 32-bit signed integer (max 2,147,483,647) |
| Q9 | Zero or negative numbers | 2 populations equal to 0 (Bouvet Island, Heard Island and McDonald Islands), already excluded by Q1 | `CHECK` constraints |
| Q10 | Countries kept per region | Africa 59 - Americas 56 - Asia 50 - Europe 53 - Oceania 27 - Antarctic 0 | Sum matches Q7; the Antarctic region would be empty |
 
### Conceptual data model (MCD)
 
> ![mcd in looping version](https://i77.servimg.com/u/f77/19/56/54/71/mcd_lo11.png)
 
**Entities**
 
| Entity | Identifier | Properties |
|---|---|---|
| PAYS | code iso deux lettres | nom commun du pays, lien du drapeau du pays, superficie, population |
| SOUS-REGION | sous-région | / |
| REGION | région | / |
 
`nom commun du pays` is shown in **bold but not underlined**: it is a second discriminant (candidate key). The ISO code was retained as identifier. It's defined by the international standard ISO 3166-1 alpha-2 which makes it stable over time, where a country name can change. The country name remains a candidate key: it is unique (checked by a query on the 254 countries and guaranteed by the business rule), which is enforced by the `UNIQUE NOT NULL` constraint.
 
**Relationships and cardinalities**
 
| Relationship | Cardinalities | Reading | Evidence |
|---|---|---|---|
| PAYS - **se situer** - SOUS-REGION | 1,1 / 1,n | A country is located in exactly one subregion; a subregion groups one or more countries | Q1 + Q7: every kept country has a subregion |
| SOUS-REGION - **appartenir** - REGION | 1,1 / 1,n | A subregion belongs to exactly one region; a region contains one or more subregions | Q6 and Q3 |
 
**Design decisions**
 
| Decision | Justification |
|---|---|
| Three entities instead of one | The region depends on the subregion, not directly on the country (Q6). Keeping it in the country would repeat the same value on many rows and allow inconsistencies (typos, partial updates). |
| ISO alpha-2 code as identifier of PAYS | It is defined by the international standard **ISO 3166-1 alpha-2**, so it is stable over time, whereas a country name can change. |
| Country name as candidate key | It is unique (checked by query on the 254 countries and guaranteed by the business rule). |
| Name as identifier of SOUS-REGION and REGION | Each of the 24 subregion names corresponds to only one subregion (Q3, Q6), so the name is enough to identify it. |
| No relative identifier / no composite key for SOUS-REGION | A subregion **depends** on its region (1,1 cardinality) but does not need the region to be **identified**. Relative identification is only needed when the same name can exist under several parents. |
| No Antarctic region | All its countries are excluded (Q10). It would be a region with no subregion, which contradicts the 1,n cardinality. Confirmed by the Product Owner. |
| No inter-relationship constraint | There is only one path between PAYS and REGION, so there is nothing to constrain between two relationships. |
 
### Logical data model (MLD-R)
 
> ![MLD from Looping](https://i77.servimg.com/u/f77/19/56/54/71/mld_lo11.png)
 
| Table | Primary key | Foreign key | Other columns |
|---|---|---|---|
| `t_regions` | `region` | / | / |
| `t_subregions` | `subregion` | `region` -> `t_regions` | / |
| `t_countries` | `iso_code_alpha_2` | `subregion` -> `t_subregions` | `country_name` (candidate key), `flag_url`, `area_kilometers`, `population` |
 
**Transformation rules applied:** entities -> tables, properties -> columns, identifiers -> primary keys, 1,1 relationships -> foreign keys on the 1,1 side.
 
**Normal forms**
 
| Form | Check | Result |
|---|---|---|
| 1NF | Every attribute is atomic in this business context | All tables |
| 2NF | Every primary key is a single column, so no partial dependency is possible | All tables |
| 3NF | `t_regions`: no non-key attribute. `t_subregions`: one non-key attribute (`region`). `t_countries`: no non-key attribute depends on another non-key attribute; `country_name` is a candidate key | All tables |
 
The region was moved out of the countries table precisely to remove the transitive dependency country -> subregion -> region.
 
### Generated physical data model (MPD)
 

````sql
CREATE TABLE t_regions(
   region VARCHAR(10),
   PRIMARY KEY(region)
);
 
CREATE TABLE t_subregions(
   subregion VARCHAR(30),
   region VARCHAR(10) NOT NULL,
   PRIMARY KEY(subregion),
   FOREIGN KEY(region) REFERENCES t_regions(region)
);
 
CREATE TABLE t_countries(
   iso_code_alpha_2 CHAR(2),
   country_name VARCHAR(50) NOT NULL,
   flag_url VARCHAR(50) NOT NULL,
   area_kilometers DECIMAL(10,2) NOT NULL CHECK (area_kilometers > 0),
   population INT NOT NULL CHECK (population > 0),
   subregion VARCHAR(30) NOT NULL,
   PRIMARY KEY(iso_code_alpha_2),
   UNIQUE(country_name),
   FOREIGN KEY(subregion) REFERENCES t_subregions(subregion)
);
````
 
**Integrity:** the constraints (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys) are the last safeguard of data integrity whatever inserts the data.
 
### Data dictionary
 
| Table | Column | API field | Type | Constraints | Description | Justification |
|---|---|---|---|---|---|---|
| `t_regions` | `region` | `region` | VARCHAR(10) | PK | Geographic region (e.g. Europe, Americas) | Max measured: 9 characters |
| `t_subregions` | `subregion` | `subregion` | VARCHAR(30) | PK | Geographic subregion (e.g. Northern Europe) | Max measured: 25 characters (Australia and New Zealand) |
| `t_subregions` | `region` | / | VARCHAR(10) | FK, NOT NULL | Region the subregion belongs to | 1,1 cardinality |
| `t_countries` | `iso_code_alpha_2` | `codes.alpha_2` | CHAR(2) | PK | ISO 3166-1 alpha-2 code | Fixed length guaranteed by the standard |
| `t_countries` | `country_name` | `names.common` | VARCHAR(50) | NOT NULL, UNIQUE | Common name in English | Max measured: 44 characters (Saint Helena, Ascension and Tristan da Cunha); no duplicate |
| `t_countries` | `flag_url` | `flag.url_svg` | VARCHAR(45) | NOT NULL | URL of the SVG flag | All 254 URLs measured at 45 characters. Observation, not a guarantee: if the provider changes its format, the insertion fails and the problem is detected immediately |
| `t_countries` | `area_kilometers` | `area.kilometers` | DECIMAL(10,2) | NOT NULL, CHECK > 0 | Area in km² | Max: 17,098,242 (Russia, 8 digits before the decimal point); min: 0.44 (Vatican City); a country always has a positive area |
| `t_countries` | `population` | `population` | INT | NOT NULL, CHECK > 0 | Number of inhabitants | Max: 1,429,404,000 (India), within the INT limit of 2,147,483,647; a population of 0 is inconsistent (PO decision) |
| `t_countries` | `subregion` | `subregion` | VARCHAR(30) | FK, NOT NULL | Subregion the country is located in | 1,1 cardinality |





# Design: Add Indicator Values

Data model of the ticket "add indicator values": for a country and a year, the user records up to four environmental indicators.

## 1. Business rules used

- A row holds the indicators of **one country for one year**.
- Four indicators are managed, with these units (given by the PO):

| Indicator | Unit |
|---|---|
| CO₂ emissions | Mt |
| Renewable energy share | % |
| Forest area | % |
| PM2.5 exposure | µg/m³ |

- At least one indicator must be filled in. The others are optional.
- The two percentages are between 0 and 100. CO₂ and PM2.5 are 0 or more.
- A country has only one row per year.

## 2. MCD (conceptual model)



<img width="525" height="526" alt="mcd-indicateur" src="https://github.com/user-attachments/assets/ff91ea76-e4e5-4a08-af5e-6245f106d63b" />




| Element | Description |
|---|---|
| `COUNTRY` | A country, identified by its ISO code (full entity defined in the "Import countries" ticket) |
| `INDICATOR` | The indicators of a country for one year. Identified by `year`, relative to the country `(R)`. Attributes: CO₂ emissions, PM2.5 exposure, forest area, renewable energy |
| Association | A country has 0 to n yearly indicator rows. A yearly row belongs to exactly 1 country. |

Cardinalities:
- `COUNTRY` (0,n): a country can have no row, or many (one per year).
- `INDICATOR` (1,1)(R): a row belongs to exactly one country, and its identity depends on that country.

The MCD has no technical element (no type, no constraint, no technical id).

## 3. MLD (relational model)



<img width="532" height="526" alt="mld-indicateur" src="https://github.com/user-attachments/assets/61541265-d4a0-436c-b298-5d7786aaa4a6" />
 




Legend: **bold** = primary key, `#` = foreign key.

MLD generated by Looping (natural keys):

- COUNTRY (**iso_code**)
- INDICATOR (**#iso_code**, **year_**, co2_emissions, pm25_exposure, forest_area, renewable_energy)

MLD adopted by the team (technical ids, used in the DDL):

- t_countries (**id_country**, iso, country_name, flag_url, area_kilometers, population, #subregion_id)
- t_indicators (**id_indicator**, #id_country, year_, co2_emissions, renewable_energy, forest_area, pm25_exposure)
  - unique constraint on (id_country, year_)

### Differences between the Looping MLD and the DDL

| Looping MLD | DDL | Why |
|---|---|---|
| Primary key `(iso_code, year_)` | Primary key `id_indicator` + `UNIQUE (id_country, year_)` | The trainer asked for a technical id on every table. The business rule "one row per country and year" is kept by the unique constraint. |
| Foreign key `iso_code` | Foreign key `id_country` to `t_countries (id_country)` | `t_countries` has its own technical id. |
| `pm2.5_emissions` | `pm25_exposure` | Name aligned with the PO's wording. A dot is not allowed in a column name. |
| No type, no check | Types and `CHECK` constraints | Technical details belong to the DDL, not to the MCD or the MLD. |

## 4. Normal forms

| Form | Result | Why |
|---|---|---|
| 1NF | Yes | Every column holds one value. Every table has a primary key. |
| 2NF | Yes | Each indicator depends on the whole natural key (country and year), not on a part of it. |
| 3NF | Yes | No non-key column depends on another non-key column. The four indicators are independent measures. |
| BCNF | Yes | The only determinants are candidate keys: `id_indicator` and `(id_country, year_)`. |

## 5. DDL (SQL script)

Run it **after** `t_countries`. File: `data/02_create_t_indicators.sql`

```sql
-- delete the tables
DROP TABLE IF EXISTS t_indicators;

-- create table t_indicators
CREATE TABLE t_indicators
(
    id_indicator     INT GENERATED ALWAYS AS IDENTITY,
    id_country       INT     NOT NULL,
    year_            INTEGER NOT NULL,
    co2_emissions    DECIMAL(14, 2), -- Mt
    renewable_energy DECIMAL(5, 2),  -- %
    forest_area      DECIMAL(5, 2),  -- %
    pm25_exposure    DECIMAL(7, 2),  -- µg/m³

    CONSTRAINT pk_indicators                  PRIMARY KEY (id_indicator),
    CONSTRAINT uk_indicators_country_year     UNIQUE (id_country, year_),
    CONSTRAINT ck_indicators_co2_emissions    CHECK (co2_emissions >= 0),
    CONSTRAINT ck_indicators_renewable_energy CHECK (renewable_energy BETWEEN 0 AND 100),
    CONSTRAINT ck_indicators_forest_area      CHECK (forest_area BETWEEN 0 AND 100),
    CONSTRAINT ck_indicators_pm25_exposure    CHECK (pm25_exposure >= 0),

    CONSTRAINT ck_indicators_at_least_one     CHECK (
        co2_emissions IS NOT NULL OR renewable_energy IS NOT NULL
        OR forest_area IS NOT NULL OR pm25_exposure IS NOT NULL
    ),

    CONSTRAINT fk_indicators_country FOREIGN KEY (id_country) REFERENCES t_countries (id_country)
);
```

### Where each rule is enforced

| Rule | Database | Backend |
|---|---|---|
| One row per country and year | `uk_indicators_country_year` | Check before saving, error 409 |
| At least one indicator | `ck_indicators_at_least_one` | Check before saving, error 400 |
| Percentages between 0 and 100 | `ck_indicators_renewable_energy`, `ck_indicators_forest_area` | Validation of the request |
| CO₂ and PM2.5 are 0 or more | `ck_indicators_co2_emissions`, `ck_indicators_pm25_exposure` | Validation of the request |
| The country exists | `fk_indicators_country` | Search of the country, error 404 |
| Units | Not stored: written in the column comments | Shown in the form |



 
 ---

# Design: Create Monitoring Note

Data model of the ticket "create monitoring note": a user can create a monitoring note associated with a country.

## 1. Business rules used

- A monitoring note must be associated with exactly one country.
- A country can have zero or several monitoring notes.
- Each note has a mandatory title, a date and content.
- The title cannot exceed 255 characters.
- The content cannot exceed 10,000 characters.
- The note date defaults to the current date but can be manually changed by the user.
- Each note has a unique timestamp generated automatically by the backend.
- The timestamp is a technical identifier and is not visible or editable by the user.

## 2. MCD (conceptual model)

<img width="494" height="322" alt="MCD notes" src="https://github.com/user-attachments/assets/44729292-9ac2-4b6d-b187-9d62d215e561" />

**Entities**

| Entity | Identifier | Properties |
|---|---|---|
| NOTE | timestamp | title, date, content |
| COUNTRY | ISO code | / |

**Relationships and cardinalities**

| Relationship | Cardinalities | Reading | Evidence |
|---|---|---|---|
| COUNTRY - RELATE - NOTE | 0,n / 1,1 | A country can have zero or several notes. Each note belongs to exactly one country. | Business rule |

The MCD represents the business concepts and their relationships. It does not contain technical details such as SQL data types or constraints.

## 3. MLD 

<img width="284" height="193" alt="MLD notes " src="https://github.com/user-attachments/assets/1e3159c9-a379-46e0-bc40-8094fcac7ec7" />


| Table | Primary key | Foreign key | Other columns |
|---|---|---|---|
| `t_notes` | `note_timestamp` | `id_country` → `t_countries(id_country)` | `note_title`, `note_content` |

**Transformation rules applied:**

Entities → tables, properties → columns, identifiers → primary keys, relationships → foreign keys.

## 4. Normal forms

| Form | Check | Result |
|---|---|---|
| 1NF | Every attribute contains one atomic value. | `t_notes` |
| 2NF | The primary key is a single column, so no partial dependency is possible. | `t_notes` |
| 3NF | No non-key attribute depends on another non-key attribute. | `t_notes` |

## 5. DDL (SQL script)

Run it **after** `t_countries`.

File: `database/notes/01_create_t_notes.sql`

```sql
CREATE TABLE t_notes (
    note_timestamp TIMESTAMP NOT NULL PRIMARY KEY,
    id_country INT NOT NULL,
    note_title VARCHAR(255) NOT NULL,
    note_content VARCHAR(10000) NOT NULL,

    CONSTRAINT fk_t_note_country
        FOREIGN KEY (id_country)
        REFERENCES t_countries (id_country)
);

## 6. Data dictionary

| Table | Column | API field | Type | Constraints | Description | Justification |
|---|---|---|---|---|---|---|
| `t_notes` | `note_timestamp` | Generated by backend | TIMESTAMP | PK, NOT NULL | Unique technical identifier of the note | Generated automatically by the backend |
| `t_notes` | `id_country` | `countryId` | INT | FK, NOT NULL | Identifier of the country associated with the note | A note must belong to exactly one country |
| `t_notes` | `note_title` | `noteTitle` | VARCHAR(255) | NOT NULL | Title of the monitoring note | Maximum length defined by the business rule |
| `t_notes` | `note_content` | `noteContent` | VARCHAR(10000) | NOT NULL | Content of the monitoring note | Maximum length defined by the business rule |