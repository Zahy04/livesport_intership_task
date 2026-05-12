# Livesport Data Engineer Task: Data Quality Analysis

**Candidate:** Roman Zahrádka

**Date:** 11/05/2026

## Overview

This report documents the data quality analysis performed on two datasets
provided by an affiliate partner: `players_data_v1` and `players_data_v2`.
The analysis investigates row count discrepancies, missing values, duplicates,
numerical variances, date inconsistencies, and relational integrity.

---

### 1. Row Count Comparison

**Difference Identified:** The tables do not have the same number of rows. There are no completely new
`user_id`s in the second table. The discrepancy is caused by a higher
frequency of records for the same `user_id` and `as_of` dates in version 2.

**Affected Rows:** 

* `players_data_v1`: 197,516 rows

* `players_data_v2`: 205,070 rows

**SQL Queries:**

```sql
-- Compare total row counts
SELECT COUNT(*) FROM players_data_v1; 
SELECT COUNT(*) FROM players_data_v2; 

-- Check for completely new users in v2
SELECT COUNT(*) AS new_users_in_v2
FROM players_data_v2
WHERE user_id NOT IN (
    SELECT user_id FROM players_data_v1
);

-- Identify where the row count difference comes from
SELECT
    COALESCE(v1.as_of, v2.as_of) AS datum_as_of,
    v1.pocet_v1,
    v2.pocet_v2,
    COALESCE(v2.pocet_v2, 0) - COALESCE(v1.pocet_v1, 0) AS rozdil
FROM (
    SELECT as_of, COUNT(*) AS pocet_v1 
    FROM players_data_v1 GROUP BY as_of
) v1
FULL OUTER JOIN (
    SELECT as_of, COUNT(*) AS pocet_v2 
    FROM players_data_v2 GROUP BY as_of
) v2 ON v1.as_of = v2.as_of
WHERE COALESCE(v1.pocet_v1, 0) <> COALESCE(v2.pocet_v2, 0)
ORDER BY datum_as_of;

```

---

### 2. Missing Values

**Difference Identified:** Both tables contain missing values in tracker dimensions. `players_data_v1`
is missing both `tracker_id` and `tracker_name` values. `players_data_v2`
is only missing `tracker_name` values, but in a higher quantity.

**Affected Rows:**

* `players_data_v1`: 982 missing `tracker_id`, 11,760 missing `tracker_name`
* `players_data_v2`: 12,265 missing `tracker_name`

**SQL Query:**

```sql
SELECT
    'players_data_v1' AS table_name,
    COUNT(*) FILTER (
        WHERE tracker_id IS NULL OR TRIM(tracker_id) = ''
    ) AS missing_tracker_id,
    COUNT(*) FILTER (
        WHERE tracker_name IS NULL OR TRIM(tracker_name) = ''
    ) AS missing_tracker_name
FROM players_data_v1

UNION ALL

SELECT
    'players_data_v2' AS table_name,
    COUNT(*) FILTER (
        WHERE tracker_id IS NULL OR TRIM(tracker_id) = ''
    ) AS missing_tracker_id,
    COUNT(*) FILTER (
        WHERE tracker_name IS NULL OR TRIM(tracker_name) = ''
    ) AS missing_tracker_name
FROM players_data_v2;

```

---

### 3. Duplicate Records

**Difference Identified:** Both tables contain 100% exact row duplicates across all columns. Neither
`user_id` nor the tuple `(as_of, user_id)` serves as a unique primary key.
The duplication issue is much more prominent in the second dataset.

**Affected Rows:**

* `players_data_v1`: 39 duplicated rows
* `players_data_v2`: 500 duplicated rows

**SQL Query:**

```sql
-- Full row duplicates in players_data_v1 
-- (repeat similar logic for v2)
SELECT
    as_of, country, tracker_id, tracker_name, user_id, 
    signup_date, signup_year, first_deposit_date, 
    first_deposit_year, first_deposit_amount, 
    sports_bets_turnover, sportsbook_net_revenue, 
    total_net_revenue, deposits, revenue, 
    project_name, platform,
    COUNT(*) as duplicate_count
FROM players_data_v1
GROUP BY
    as_of, country, tracker_id, tracker_name, user_id, 
    signup_date, signup_year, first_deposit_date, 
    first_deposit_year, first_deposit_amount, 
    sports_bets_turnover, sportsbook_net_revenue, 
    total_net_revenue, deposits, revenue, 
    project_name, platform
HAVING COUNT(*) > 1;

```

---

### 4. Numerical Discrepancies

**Difference Identified:** Comparing deduplicated data for the exact same `user_id` and `as_of` date
reveals massive inconsistencies in financial metrics between the two tables
(e.g., deposits, revenue, sports_bets_turnover).

**Affected Rows:** 196,012 matched rows exhibit differing numerical values.

**SQL Query:**

```sql
WITH deduplicated_v1 AS (
    SELECT DISTINCT 
        user_id, as_of, deposits, revenue, 
        first_deposit_amount, sports_bets_turnover, 
        total_net_revenue
    FROM players_data_v1
),
deduplicated_v2 AS (
    SELECT DISTINCT 
        user_id, as_of, deposits, revenue, 
        first_deposit_amount, sports_bets_turnover, 
        total_net_revenue
    FROM players_data_v2
)
SELECT
    v1.user_id,
    v1.as_of,
    v1.deposits AS v1_deposits, v2.deposits AS v2_deposits,
    v1.revenue AS v1_revenue, v2.revenue AS v2_revenue
FROM deduplicated_v1 v1
JOIN deduplicated_v2 v2
  ON v1.user_id = v2.user_id AND v1.as_of = v2.as_of
WHERE
    COALESCE(v1.deposits, 0) <> COALESCE(v2.deposits, 0)
    OR COALESCE(v1.revenue, 0) <> COALESCE(v2.revenue, 0)
    OR COALESCE(v1.first_deposit_amount, 0) <> 
       COALESCE(v2.first_deposit_amount, 0)
    OR COALESCE(v1.sports_bets_turnover, 0) <> 
       COALESCE(v2.sports_bets_turnover, 0)
    OR COALESCE(v1.total_net_revenue, 0) <> 
       COALESCE(v2.total_net_revenue, 0);

```

---

### 5. Date and Text Consistency

**Difference Identified:** `players_data_v2` suffers from severe date corruption regarding the
`signup_year` column. All records for this column are set to a dummy
value of `9999`, creating a complete mismatch with the `signup_date`.
Both tables also have roughly 500 dummy values for `first_deposit_year`.

**Affected Rows:** * `players_data_v2`: 205,070 rows with dummy `signup_year` (9999).

**SQL Query:**

```sql
SELECT
    'players_data_v2' AS table_version,
    COUNT(*) FILTER (
        WHERE signup_year >= 2027 OR signup_year <= 1970
    ) AS dummy_signup_years,
    COUNT(*) FILTER (
        WHERE signup_year <> EXTRACT(YEAR FROM signup_date)
    ) AS inconsistent_signup
FROM players_data_v2;

-- Verify the exact dummy value used in v2
SELECT signup_year, COUNT(*) AS count
FROM players_data_v2
GROUP BY signup_year;

```

---

### 6. Relational Integrity

**Difference Identified:** The mapping between `tracker_id` and `tracker_name` is broken across
the datasets. The same `tracker_id` corresponds to completely different
`tracker_name` values depending on which table you look at.

**Affected Rows:** 28 unique `tracker_id`s map to multiple different tracker names.

**SQL Query:**

```sql
SELECT
    tracker_id,
    COUNT(DISTINCT tracker_name) as unique_names_count,
    STRING_AGG(DISTINCT tracker_name, ' | ') as names_found
FROM (
    SELECT tracker_id, tracker_name FROM players_data_v1
    UNION ALL
    SELECT tracker_id, tracker_name FROM players_data_v2
) as combined_trackers
WHERE tracker_id IS NOT NULL 
  AND TRIM(tracker_id) <> ''
GROUP BY tracker_id
HAVING COUNT(DISTINCT tracker_name) > 1
ORDER BY unique_names_count DESC;

```
