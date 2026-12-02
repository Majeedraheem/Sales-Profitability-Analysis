# Sales and Profitability Analysis | Tableau

I built five Tableau views to help a retail team identify where strong sales mask losses and decide which products, markets, and discount bands to investigate first. I compared sales and profit by product subcategory, then used regional, discount, monthly, and geographic views to examine where the losses appeared.

**Main finding.** Tables ranked fourth in sales in the dashboard, at approximately **$208,000**, and showed the largest loss, about **$17,800**. That implies a profit margin of approximately **−8.5%**.

## What I found

### Tables sold well and still lost money

I ranked subcategories by sales and used color to show profit. The Tables bar is fourth by sales, while its color is at the negative end of the profit scale. This view helps explain why sales alone can miss a margin problem.

![Tableau sales by subcategory with profit indicated by color](Images/Sales_Profit.jpg)

### Tables were profitable in the West

The regional view shows losses for Tables in Central, East, and South, and positive profit in the West. The East appears to have the largest Tables loss. That makes it a starting point for an order-level review and gives the team a profitable region to compare after checking product mix.

![Tableau sales and profit by subcategory and region](Images/Sales_Profit_ByRegion.jpg)

### Higher discounts coincided with lower profit

The scatterplot shows a downward relationship between discount and profit in the displayed view. The pattern supports comparing products within the same region and discount band, with product costs and mix taken into account.

![Tableau scatterplot of profit versus discount](Images/Discount_Effect.jpg)

### A late-2023 loss stands out in the monthly view

The monthly profit view shows a sharp dip late in 2023. Use that period to narrow the order review and compare product mix, discounts, and costs with surrounding months.

![Tableau monthly profit trend and monthly profit bars](Images/Profit_Trend_Years.jpg)

### Geographic views help narrow the investigation

The state or province map and city map show how the displayed profit varies within larger regions. These views help identify markets for a more detailed order review.

![Tableau profit maps by state or province and city](Images/Profit_Region_City.jpg)

## How I checked the findings

I read the sales ranking from bar order and axis labels, checked profit against the color legends, and compared the direction of Tables profit across the regional panels. I calculated approximate profit margin as total profit divided by total sales using the values visible in the overview.

The repository contains the five exported Tableau screenshots. Exact totals, filter settings, and order-level explanations require the source data and Tableau workbook. The discount finding is an observed association.

## What action this supports

Start with Tables orders in the East. Compare product-level sales, profit, margin, and order volume by discount band. Use comparable products in the West as a reference. If losses cluster in specific products or discount bands, test a targeted pricing change and track margin, sales, and order volume.
