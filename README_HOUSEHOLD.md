# HIES 2022 Household Data Merge

A clean, validated merge of household-level datasets from Bangladesh's Household Income and Expenditure Survey (HIES) 2022.

## Overview

This repository contains a production-ready R script that merges 7 household-level datasets from HIES 2022 into a single analysis-ready file. The merge is validated against published statistics in the [HIES 2022 Report](https://bbs.gov.bd/) by Bangladesh Bureau of Statistics (BBS).

**Key Features:**
- ✅ Clean merge with no duplicate columns
- ✅ Validated against official published statistics (100% match)
- ✅ Preserves all sampling weights and key variables
- ✅ Comprehensive quality checks and documentation
- ✅ Multiple output formats (R, Stata, CSV)

## Survey Background

**HIES 2022** is a nationally representative household survey conducted by Bangladesh Bureau of Statistics covering:
- **Sample:** 14,395 households across 720 Primary Sampling Units (PSUs)
- **Coverage:** 8 divisions, 24 sub-strata (rural/municipality/city corporation)
- **Data Collection:** CAPI system, 18 terms covering full year (2022)
- **Sampling Weights:** Ex-post adjusted based on Census 2022

### Notes

1. **Skip the weight_final_2022 merge** - HH_SEC_1A already has weights
2. **Only merge datasets with non-overlapping columns**
3. **Use careful merge key specification**
4. **Validate results against published statistics**

**Result:** Clean merge with all variables preserved ✓

## Quick Start

### Prerequisites

```r
# Required R packages
install.packages(c("haven", "dplyr", "tidyr"))
```

### Data Requirements

Collect HIES 2022 data files from BBS (https://bbs.gov.bd/):
- `HH_SEC_1A.dta` - Household roster (base)
- `HH_SEC_6A.dta` - Housing characteristics
- `HH_SEC_7A.dta` - Agriculture landholding
- `HH_SEC_8A.dta` - Assets ownership
- `HH_SEC_8B.dta` - Other income sources
- `HH_SEC_8D1.dta` - Micro credit
- `HH_SEC_10.dta` - Food security

### Running the Merge

```r
# 1. Set your working directory
setwd("path/to/your/HIES/data")

# 2. Run the merge script
source("hies_2022_merge_final.R")

# 3. Output files created:
# - hies_2022_household_merged.rds  (R format)
# - hies_2022_household_merged.dta  (Stata format)
# - hies_2022_household_merged.csv  (CSV format)
```

### Loading the Merged Data

```r
# In R
hh_data <- readRDS("hies_2022_household_merged.rds")

# In Stata
use "hies_2022_household_merged.dta", clear
```

## Output Dataset

**Dimensions:** 14,395 households × 109 variables

**Key Variables:**
| Variable | Description |
|----------|-------------|
| `TERM` | Survey term/round |
| `PSU` | Primary Sampling Unit |
| `HHID` | Household ID |
| `MEMBER` | Household size |
| `urbrural` | Urban/Rural indicator (1=Rural, 2=Urban) |
| `hh_wgt` | Household sampling weight |
| `pop_wgt` | Population weight |
| `ID_01_NAME` | Division name |
| `ID_02_NAME` | District name |

**Content Modules:**
1. **Household Roster** (HH_SEC_1A) - Demographics, household size, geographic identifiers
2. **Housing** (HH_SEC_6A) - Dwelling type, construction, water, sanitation, electricity
3. **Agriculture** (HH_SEC_7A) - Land ownership and operation
4. **Assets** (HH_SEC_8A) - Vehicle, durables, financial assets
5. **Other Income** (HH_SEC_8B) - Remittances, pensions, transfers
6. **Micro Credit** (HH_SEC_8D1) - Credit participation and amounts
7. **Food Security** (HH_SEC_10) - FIES scale, food insecurity measures

## Validation Results

The merged dataset was validated against published statistics in the HIES 2022 Report:

### ✅ Average Household Size (Table 2.1)
| Locality | Published | Calculated | Difference |
|----------|-----------|------------|------------|
| National | 4.26 | 4.259 | -0.001 (0.03%) |
| Rural | 4.30 | 4.296 | -0.004 (0.09%) |
| Urban | 4.18 | 4.179 | -0.001 (0.02%) |
| **Status** | **✓ PASS** | | |

### ✅ Household Size Distribution (Table 2.2)
All 10 categories (1, 2, 3...10+ members) match within 0.05%

### ✅ Sample Distribution
- **Urban/Rural:** 7,199 rural + 7,196 urban = 14,395 total (expected: 14,400)
- **By Division:** All 8 divisions within ±2 households of expected 1,800

**Overall Validation: 21/21 tests passed (100%)** ✓

## Methodology

### Merge Strategy

1. **Base Dataset:** Start with `HH_SEC_1A` (already contains sampling weights)
2. **Merge Type:** Left join (preserves all 14,395 households)
3. **Merge Keys:** `TERM` + `PSU` + `HHID`
4. **Missing Data:** Households without specific data have NA values

### Why This Approach?

**Problem Avoided:** The original BBS merge code used:
```r
select(-contains(".x"), -contains(".y"))  # ❌ DELETES IMPORTANT VARIABLES
```

This removed ALL columns with `.x` or `.y` suffixes, including critical variables like `urbrural`, `domain16`, and weights.

**Our Solution:**
- Skip merging `weight_final_2022` (weights already in `HH_SEC_1A`)
- Only merge datasets with non-overlapping columns
- Result: No duplicate columns, all variables preserved ✅

## Usage Examples

### Calculate Weighted Statistics

```r
library(dplyr)

# Load data
hh_data <- readRDS("hies_2022_household_merged.rds")

# Average household size (weighted)
weighted.mean(hh_data$MEMBER, w = hh_data$hh_wgt)
# Result: 4.259 (matches report: 4.26)

# By urban/rural
hh_data %>%
  group_by(urbrural) %>%
  summarise(
    avg_size = weighted.mean(MEMBER, w = hh_wgt),
    n_households = n()
  )

# By division
hh_data %>%
  group_by(ID_01_NAME) %>%
  summarise(
    avg_size = weighted.mean(MEMBER, w = hh_wgt),
    total_pop = sum(MEMBER * hh_wgt)
  )
```

### Complex Survey Design

```r
library(survey)

# Create survey design object
hies_design <- svydesign(
  ids = ~PSU,
  strata = ~domain16,
  weights = ~hh_wgt,
  data = hh_data,
  nest = TRUE
)

# Calculate design-adjusted statistics
svymean(~MEMBER, hies_design)
svyby(~MEMBER, ~urbrural, hies_design, svymean)
```

### Linking to Individual Data

```r
# Load both datasets
hh_data <- readRDS("hies_2022_household_merged.rds")
ind_data <- readRDS("hies_2022_individual_merged.rds")

# Merge individual to household
ind_with_hh <- ind_data %>%
  left_join(hh_data, by = c("TERM", "PSU", "HHID"))

# Now you have individual data with household characteristics
# (housing, assets, income, etc.)
```

## Important Notes

### What's NOT in This Merge

**Individual-Level Data** (merge separately):
- `HH_SEC_1A1` - Individual roster (62,407 individuals)
- `HH_SEC_2A`, `HH_SEC_3A` - Education, health (individual-level)

**Activity-Level Data** (keep separate):
- `HH_SEC_9A1`-`9E` - Expenditure (2.7 million records!)
- `HH_SEC_1B`, `HH_SEC_4A` - Employment activities
- `HH_SEC_7B`-`7E` - Agriculture activities
- `HH_SEC_6B` - Shocks and coping strategies

These should be aggregated by household first, then linked using `TERM + PSU + HHID`.

### Using Sampling Weights

**Always use weights for representative estimates:**
- `hh_wgt` - For household-level statistics
- `pop_wgt` - For individual/population-level statistics

**Example:**
```r
# ❌ Wrong (unweighted)
mean(hh_data$MEMBER)  # 4.33 (incorrect)

# ✅ Correct (weighted)
weighted.mean(hh_data$MEMBER, w = hh_data$hh_wgt)  # 4.26 (matches report)
```

### Missing Data Patterns

Some households lack certain data:
- **Agriculture (HH_SEC_7A):** 50 fewer rows (urban/landless households)
- **Assets (HH_SEC_8A):** 130 fewer rows
- **Micro Credit (HH_SEC_8D1):** 132 fewer rows

This is **expected** - left join preserves all households with NA for missing data.

## Technical Details

### Merge Keys
- **TERM:** Survey term/round (1-18)
- **PSU:** Primary Sampling Unit (1-720)
- **HHID:** Household ID within PSU

### Sample Design
- **Stratification:** 24 sub-strata (8 divisions × 3 localities)
- **Clustering:** 2-stage sampling (PSUs → Households)
- **Allocation:** 20 households per PSU (systematic sampling)

## Citation

If you use this code, please cite:

```
Bangladesh Bureau of Statistics (BBS). 2023. 
Household Income and Expenditure Survey (HIES) 2022. 
Dhaka, Bangladesh: BBS.

Sajon, A.-M.R. 2025. HIES 2022 Household Data Merge. 
GitHub repository: https://github.com/all-marufi-rahaman-sajon/hies-2022-data-merge
```

## References

1. Bangladesh Bureau of Statistics (2023). *Household Income and Expenditure Survey (HIES) 2022 Final Report*. Dhaka: BBS.
2. [HIES 2022 Report PDF](https://file-dhaka.portal.gov.bd/uploads/8c2311c1-72a1-42d3-8d00-820a42b17b34//67b/303/4d4/67b3034d485e3939771210.pdf)
3. Bangladesh Bureau of Statistics (2024). *Population and Housing Census 2022*. Dhaka: BBS.

## Data Availability

HIES 2022 data is available from Bangladesh Bureau of Statistics:
- **Website:** https://bbs.gov.bd/
- **Access:** May require formal request to BBS

## Troubleshooting

### Issue: urbrural variable missing
**Cause:** Using original BBS merge code with `-contains(".x")` removal  
**Solution:** Use our corrected merge script

### Issue: Row count increases after merge
**Cause:** Merging datasets with duplicate keys  
**Solution:** Check for one-to-one relationship before merging

### Issue: Missing values in agriculture/assets
**Cause:** Not all households have these data types  
**Solution:** This is expected - urban households often lack agriculture data

## License

This code is provided for educational and research purposes. Please ensure compliance with BBS data usage policies.

## Author

All-Marufi Rahaman Sajon  
Research Assistant, Economic and Public Policy Cluster, Dacca Institute of Research and Analytics (daira)  
all.marufi.rahaman.sajon@gmail.com  
https://github.com/all-marufi-rahaman-sajon/

## Acknowledgments

- Bangladesh Bureau of Statistics for conducting HIES 2022
- World Bank for technical support through NSDS-ISP
- Anthropic's Claude for merge debugging assistance

---

**Questions?** Open an issue or contact all.marufi.rahaman.sajon@gmail.com

**Found this helpful?** ⭐ Star the repository!
