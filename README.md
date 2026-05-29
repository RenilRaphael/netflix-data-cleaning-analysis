# Netflix Catalog Data Cleaning & Exploratory Analysis (EDA)

A comprehensive data engineering and exploratory data analysis project focused on cleaning, restructuring, and profiling the raw Netflix titles dataset. 

##  Project Overview
Raw datasets in production environments are frequently messy, misaligned, and incomplete. This project demonstrates a production-ready data cleaning pipeline using **Python** and **Pandas**, transforming a corrupted dataset of 8,796 titles into a pristine asset ready for downstream Business Intelligence (BI) dashboards or machine learning models.

### Key Insights Unlocked:
* **The Catalog Split:** The Netflix catalog is heavily weighted toward **Movies (69.7%)** rather than **TV Shows (30.3%)**.
* **Global Production Shifts:** Content additions skyrocketed between 2016 and 2019. However, during 2020–2021, Movie additions dropped sharply while TV Show additions remained stable, highlighting global film production pauses during the pandemic.
* **The Co-Production Matrix:** Standard aggregations heavily undercount international contributions. By building a non-destructive string explosion pipeline, this analysis revealed that the **United Kingdom** participates in nearly double the amount of content (803 titles) than a superficial count would suggest (418 titles).

---

##  Data Cleaning Architecture & "Gotchas" Fixed

Rather than blindly dropping rows with missing values (which would wipe out over 30% of the dataset), this pipeline uses strategic imputation and investigative restructuring to protect data integrity.

### 1. The Column-Shift Bug (The Louis C.K. Anomaly)
A system alignment error caused data for specific stand-up comedy specials (e.g., *Louis C.K. 2017*) to shift one column to the left. This caused runtimes (e.g., `"74 min"`) to leak into the `rating` column, while leaving the true `duration` column null.
A generic `.dropna()` rule would have completely deleted these valid rows.
* **The Fix:** Detect numerical strings containing `"min"` inside the `rating` column, surgically parse and move those values to the new numeric runtime fields, and reset the corrupted ratings to `'Unknown'`.

### 2. The Cascading Deletion Trap
Moving shifted text out of the `rating` column naturally created temporary `NaN` gaps. Configured a strict order of operations where structural gaps are immediately filled with `'Unknown'` placeholders *before* targeting specific null fields (like `date_added`), preventing unintended mass data loss.

### 3. Structural Feature Engineering
The raw `duration` column mixed strings of different mathematical units (minutes for movies, seasons for TV shows) into a single text block.
Engineered two precise numerical columns: `duration_mins` (float) and `duration_seasons` (float). 

### 4. Multi-Column Content Deduplication
Duplicate entries existed under completely unique primary keys (`show_id`). For example, the movie *"Consequences"* (2014, Turkey) was recorded twice under different IDs (`s3372` and `s6530`).
Avoided generic `drop_duplicates()` on the whole frame. Targeted a subset of core attributes (`title`, `type`) to isolate and remove duplicate content while preserving structural rows.

---
