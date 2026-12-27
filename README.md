# superstore-sales-analysis
Sales and profit analysis of the Sample Superstore dataset using Python, Pandas, and Matplotlib
# Sample Superstore Sales & Profit Analysis

An exploratory data analysis (EDA) of the Kaggle **Sample Superstore** dataset (9,994 rows, 2014–2017) built with Python, Pandas, and Matplotlib in Google Colab.

## Key Business Questions & Findings
1. **Which sub-categories sell the most?**
   - Highest sales: **Phones** | Lowest sales: **Fasteners**
   ![Sales by Sub-Category](sales.png)

2. **Which sub-categories are the most (and least) profitable?**
   - High sales do not always equal high profit; certain sub-categories dip below $0 and lose money overall.
   ![Profit by Sub-Category](profit.png)

3. **How do discounts affect profit?**
   - Average profit typically turns negative once discounts exceed roughly **20%**, showing that heavy discounting erodes margins.
   ![Average Profit by Discount Level](discount_profit.png)

4. **How have sales trended over time?**
   - Sales follow a strong seasonal pattern, typically peaking in **November–December** and dipping in **January–February**.
   ![Monthly Sales Trend](monthly_sales.png)

5. **Which regions drive the most sales and profit?**
   - Regional comparison highlights total revenue alongside net profit across all four U.S. regions.
   ![Sales and Profit by Region](region_summary.png)

## Tools Used
- **Python** (Pandas, Matplotlib)
- **Google Colab**
