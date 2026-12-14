# Excel Data Sorting & Filtering: Adventure Works Product Inventory

Two Excel case studies that make a 150-item product inventory easier to read and search, using **alpha-numeric sorting, multi-level sorting and filtering** to answer real inventory questions.

**Tools:** Microsoft Excel · Sort (single and multi-level) · AutoFilter · Text Filters · COUNTIFS

---

## Business Problem

Alex at Adventure Works is preparing the product inventory file for a management review and needs it to be easy to read and easy to search. Jamie, a colleague, also has five specific questions about the inventory that need exact answers.

## Dataset

| Item | Detail |
|---|---|
| File | `Adventure_Works_Inventory_Sorting_Filtering.xlsx` |
| Sheet | `Products`: 150 product listings, 9 columns |
| Columns | Category · Date Entered · Product Name · Supplier · Unit Price · Units In Stock · Units On Order · Reorder Level · Discontinued |
| Categories | Frames (74), Tyres (34), Gear Components (20), Saddles (12), Brake System (10) |
| Suppliers | 5: Imortadores Neptuno, Tyresaz, Z123, Sadleab, Cyclesaz |
| Data quality | No missing values |

## Case Study 1: Sorting

Reorganised the inventory so information is quick to find:

- Sorted by **Product Name**, ascending and descending (text sort)
- Sorted by **Date Entered**, oldest first (date sort, since Excel stores dates as numbers)
- Sorted by **Supplier** (A to Z)
- Applied a **multi-level sort**: Supplier ascending, then Units In Stock descending

## Case Study 2: Filtering and Answers

Jamie's five questions, answered with filters (and checked with live `COUNTIF`/`COUNTIFS` formulas on the `Answers` sheet):

| # | Question | Answer | Filter used |
|---|---|---|---|
| 1 | Listings for gear components | **20** | Category = Gear Components |
| 2 | Orders with supplier Z123 in 2023 | **6** | Supplier = Z123, Date Entered = 2023 |
| 3 | Orders with supplier Z123 in 2022 | **2** | Supplier = Z123, Date Entered = 2022 |
| 4 | Orders for mountain bike frames | **22** | Product Name text filter: contains "Mountain" (14 A2Mountain + 8 A1Mountain) |
| 5 | Mountain bike orders with stock over 500 | **3** | Product Name contains "Mountain", Units In Stock > 500 |

## Extra Observations from the Data

- The inventory holds **56,920 units** in stock, with 1,560 more on order.
- **Frames** are the largest category: 74 listings and 26,880 units, about 47% of all stock.
- **16 products are discontinued**, and 8 of them still hold stock (2,020 units).
- **10 products have zero units in stock.**

## Data Note

In the original exercise file, 48 of the `Date Entered` values were `=TODAY()` formulas, so they shift every day and would change the 2022 and 2023 counts over time. I saved them as fixed dates (as at 8 June 2023) so the answers above are reproducible whenever the file is opened.

## Repository Contents

| File | Description |
|---|---|
| `Adventure_Works_Inventory_Sorting_Filtering.xlsx` | The `Products` data and an `Answers` sheet with the formulas |
| `Steps-I-Followed.md` | Step-by-step notes for both case studies |
| `README.md` | Project overview and results |

## Skills Demonstrated

Sorting and multi-level sorting · AutoFilter and text filters · COUNTIF/COUNTIFS · Data checking and reproducibility · Answering business questions from raw data · Clear documentation

---

**Author:** Mohamed Bashier · Data Analyst · Power BI (PL-300) · Fabric Analytics Engineer (DP-600)
[LinkedIn](https://www.linkedin.com/in/mohamedbashirh-dabi)
