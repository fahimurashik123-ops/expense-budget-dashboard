# expense-budget-dashboard
# Automated Personal Expense & Budget Dashboard (Python)

A Python-based data pipeline and visual dashboard to automate tracking and analysis of personal expenses against a strict **RM 1,500 monthly budget cap** (Q1 2026).

## Key Features
- **Automated Categorization Engine:** Rule-based string matching + dictionaries map raw transaction descriptions to 10 categories (e.g., `"TNB"` → Utilities, `"Grab"` → Transport).
- **Data Aggregation:** `collections.defaultdict` + `datetime` group transactions by month/category, compute totals, and percentage shares.
- **Dynamic Financial Reporting:** remaining budget, daily allowance, % of cap used, automatic `OVER` flags.
- **Visual Dashboard:** KPI cards, conditional progress bars, monthly bar chart vs. RM 1,500, donut chart by category.

## Verified Dashboard Data
| KPI | Jan 2026 | Feb 2026 | Mar 2026 |
|---|---:|---:|---:|
| Monthly Cap | RM 1,500 | RM 1,500 | RM 1,500 |
| Total Spent | RM 1,418 | RM 1,574 | RM 1,424 |
| Budget Left | RM 82 | −RM 74 | RM 76 |
| % of Cap Used | 94.5% | 104.9% | 94.9% |
| Daily Allowance | RM 48.39 (27 days) | RM 53.57 (28 days) | RM 48.39 (31 days) |
| Biggest Category | Rent RM500 / 35% | Rent RM500 / 32% | Rent RM500 / 35% |

**Over-budget categories:**
- **Jan:** Transport (108%), Phone & Internet (167%), Other (363%).
- **Feb:** Groceries (116%), Transport (146%), Phone & Internet (167%), Shopping (184%), Other (150%).
- **Mar:** Groceries (123%), Transport (111%), Phone & Internet (167%), Health (133%).

**Raw Console Output (Python pipeline):**
```text
Jan 2026 [OK]
Total spent : RM1,117.00 | Budget left : RM383.00 | % of cap : 74.5%
Rent RM500.00 (44.8%) | Groceries RM183.00 (16.4%) | Transport RM108.00 (9.7%)
Phone & Internet RM100.00 (9.0%) | Utilities RM65.00 (5.8%) | Health RM45.00 (4.0%)
Shopping RM39.00 (3.5%) | Dining RM30.00 (2.7%) | Other RM25.00 (2.2%) | Entertainment RM22.00 (2.0%)

Feb 2026 [OK]
Total spent : RM1,039.00 | Budget left : RM461.00
