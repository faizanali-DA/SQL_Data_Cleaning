# SQL Data Cleaning Pipeline

**Turned a messy 1,000-row dataset into analysis-ready data using PostgreSQL — handling 12+ types of data quality issues in a single reproducible script.**

---

## The Problem

Raw data is never clean. This project tackles a deliberately messy dataset with the kinds of issues you hit in real-world banking and business data:

- **Duplicate records** hiding in plain sight
- **NULL values** scattered across critical columns
- **Inconsistent formats** — mixed date formats, case mismatches, trailing spaces
- **Invalid entries** that would break downstream analysis

## Approach

Rather than cleaning ad-hoc, I built a **sequential SQL pipeline** where each step feeds into the next — the same pattern I'd use on production data at scale.

```
Raw Data → Deduplication → NULL Handling → Standardization → Validation → Clean Output
```

### Step-by-step breakdown:

**1. Duplicate Detection & Removal**
```sql
-- Window function to identify exact duplicates
WITH duplicates AS (
    SELECT *, 
           ROW_NUMBER() OVER (PARTITION BY col1, col2, col3 ORDER BY id) AS rn
    FROM raw_data
)
DELETE FROM raw_data WHERE id IN (SELECT id FROM duplicates WHERE rn > 1);
```

**2. NULL Value Treatment**
- Categorical columns → mode imputation or 'Unknown'
- Numeric columns → median/mean based on distribution
- Date columns → flagged rather than guessed

**3. Format Standardization**
- Trimmed whitespace and normalized case
- Standardized date formats to `YYYY-MM-DD`
- Cleaned categorical values to consistent labels

**4. Data Validation**
- Row count checks before/after each step
- Constraint verification on cleaned output
- Summary statistics comparison to catch unintended changes

## Results

| Metric | Before | After |
|--------|--------|-------|
| Duplicate rows | Present | 0 |
| NULL values | Scattered | Resolved |
| Format inconsistencies | 12+ types | Standardized |
| Analysis-ready | No | Yes |

## Files

| File | Description |
|------|-------------|
| `dirtydataset.csv` | Raw messy dataset (1,000 rows) |
| `Cleaned_dataset.sql` | Complete cleaning pipeline script |
| `Cleaned_Dataset.csv` | Final clean output |

## What I Learned

- **Window functions** are the cleanest way to handle duplicates — no temp tables needed
- **Order of operations matters**: dedup first, then NULLs, then formatting — reversing the order creates phantom duplicates
- **Always validate**: row counts and summary stats after each transformation catch silent data loss

## Built With

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

*Part of my data analytics portfolio — more projects coming soon.*
