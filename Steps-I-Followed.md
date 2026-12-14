# Steps I Followed

**Goal:** Make the Adventure Works product inventory easier to read and search, then answer Jamie's five questions about it.

---

# Case Study 1: Sorting

## Step 1: Open the file and add a marker

1. Open `Adventure_Works_Inventory_Sorting_Filtering.xlsx`.
2. Go to the **Products** sheet (150 listings, 9 columns).
3. Select cells **A32:I32** and fill them with yellow (Home tab → Font group → Fill Color).
   The yellow row is a visual marker, so you can see where one row moves after each sort.

## Step 2: Sort the data

| Sort | How |
|---|---|
| **Product Name, A to Z** | Click a cell in the Product Name column, then Data tab → Sort A to Z |
| **Product Name, Z to A** | Same column, then Sort Z to A |
| **Date Entered, oldest first** | Click a cell in Date Entered, then Sort Oldest to Newest |
| **Supplier, A to Z** | Click a cell in Supplier, then Sort A to Z |
| **Multi-level sort** | Data tab → **Sort**. Level 1: Supplier (A to Z). Add Level: Units In Stock (Largest to Smallest) |

### Tips that helped

- Click inside the correct column **before** sorting.
- Excel stores dates as numbers, so sorting dates is a numeric sort.
- Watch the yellow row to confirm each sort worked.
- Use **Undo** (Ctrl+Z) to reverse a sort.

---

# Case Study 2: Filtering

## Step 1: Turn on filtering

1. Click any cell in the data.
2. Go to the **Data** tab and click **Filter**. Drop-down arrows appear on every column header.

> **Tip:** Clear the filters between questions. The record count is shown at the bottom-left of the Excel window.

## Step 2: Answer Jamie's questions

| # | Question | How to filter | Answer |
|---|---|---|---|
| 1 | How many gear components are listed? | **Category** → select only *Gear Components* | **20** |
| 2 | Orders placed with Z123 in 2023? | **Supplier** → *Z123*, then **Date Entered** → *2023* | **6** |
| 3 | Orders placed with Z123 in 2022? | Change only the **Date Entered** filter to *2022* | **2** |
| 4 | Orders for mountain bike frames? | **Product Name** → Text Filters → *Contains* "Mountain" | **22** |
| 5 | Mountain bike orders with stock over 500? | Keep the filter from #4, then **Units In Stock** → Number Filters → *Greater Than* 500 | **3** |

### Tips that helped

- For question 3, change **only one** filter.
- Mountain bike frames come in different versions (A1Mountain and A2Mountain), so a **Text Filter** that contains "Mountain" catches both.
- Do not clear the filter before question 5, because it builds on question 4.

## Step 3: Double-check with formulas

I added an **Answers** sheet with `COUNTIF` and `COUNTIFS` formulas that return the same five numbers, so the filter results are verified.

---

## Conclusion

Sorting makes data easier to read, and filtering finds exact answers quickly. Together they are a good starting point for data analysis, and they save a lot of time on large worksheets.
