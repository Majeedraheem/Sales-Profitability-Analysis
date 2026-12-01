# Sales and Profitability Analysis | Tableau

**Tables ranked fourth in sales among the product subcategories shown, yet recorded the largest loss.** This analysis uses Tableau to examine where those losses were concentrated and how profit varied with discounts.

## Key findings

| Finding | What it means |
| --- | --- |
| **About $208K in sales and $17.8K in losses** | Tables had an implied profit margin of approximately **−8.5%**. Margin is total profit divided by total sales. These figures are estimates from the dashboard screenshot. |
| **West was profitable for Tables** | Central, East, and South showed losses. The East appears to have the largest Tables loss in the regional view and is the first place to investigate. |
| **Higher discounts were associated with lower profit** | The discount scatterplot shows a downward relationship in the displayed view. Product mix and costs would need to be checked before attributing losses to discounting. |
| **The monthly view shows a sharp loss late in 2023** | Compare that period’s orders, discounts, and product mix with earlier months to investigate the decline. |

![Sales by product subcategory, colored by profit](Images/Sales_Profit.jpg)

## Recommended next step

Start with Tables orders in the East. Compare sales, profit, and profit margin by product and discount band. Use the West as a reference after checking that the product mix is comparable. If losses are concentrated in particular products or discount bands, test a targeted pricing change and track profit, sales, and order volume.

## Dashboard views

### Sales and profit by region

![Sales and profit by product subcategory and region](Images/Sales_Profit_ByRegion.jpg)

### Profit and discount

![Scatterplot showing profit versus discount](Images/Discount_Effect.jpg)

### Monthly profit trend

![Monthly profit trend and values](Images/Profit_Trend_Years.jpg)

### Profit by state or province and city

![Maps showing profit by state or province and city](Images/Profit_Region_City.jpg)

## Data and tools

The Tableau views show sales, profit, discounts, and quantity across product subcategories, regions, and customer segments. This repository contains five dashboard screenshots. The source dataset and Tableau workbook are needed to reproduce the analysis and confirm the exact totals.
