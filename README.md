# Operating Hour Optimization & Forecasting

## Executive Summary

This project uses historical point-of-sale (POS) data to determine whether staffing and seasonal operating schedules are aligned with customer demand. Data was exported from the POS system into Excel where it was cleaned and transformed to only retain necessary columns to support analysis of customer demand per operating hour. The resulting dashboards in Power BI provided stakeholders with an objective view of seasonal traffic and sales volume to accurately determine a summer schedule for 2026.  Recommendations were made to reduce operating hours to close at 3pm instead of 5pm, which was associated with a **10% growth in revenue and 12% reduction in wages expense** compared to the same period in the previous year.

<img width="1586" height="992" alt="summer_financial_comparison" src="https://github.com/user-attachments/assets/35b78694-2b57-4d55-82b3-1dad7c756741" />


## Business Problem

Last summer, my coffeehouse experienced a significant decrease in customer traffic that negatively impacted profit. This year, I needed to make sure operating hours were:
- Consistent for the community (uphold brand identity & community presence)
- Considerate of my part-time staff (who had limited summer availability)
- Aligned with customer demand
  
The objective of this project was to transform fragmented transactional data into an interactive business intelligence solution that could help me make an informed, data-driven decision about the summer hours of my coffeehouse.


## Methodology
1. Imported POS exports into Excel for cleaning and transformation
2. Created calculated columns for date dimensions to aid in sales analysis by month, day, and hour of day
3. Imported Excel sheet to Power BI where I designed interactive visuals that created new insights


## Skills & Tools

Excel: PivotTables, Excel formulas

Power BI: ETL, visualizations, dashboard development


## Results & Business Recommendations

The analysis showed that, contrary to my belief, the 4-5pm hour was less profitable than the 8-9am hour on any given day (The 3-4pm hour was also comparable to the 8-9am). The count of orders during the 10-11am hour (926) was almost surpassing the count of orders from 4-5pm every day *combined* (980).

<img width="481" height="300" alt="Hour Optimization Stacked Chart" src="https://github.com/user-attachments/assets/ee591df8-77f4-44b7-9cd3-9d19711d8c39" />



Based on these findings, if an hour reduction was to be made, I would've suggested it be the 4-5pm hour for sure, potentially next up being the 3-4pm or the 8-9am.


## Next Steps 

Because I was the general manager, I had full operational authority to execute my own recommendations and follow up for further analysis. The coffee shop changed its operating hours from 8-5pm to 8-3pm, and as I followed this project to its end, I compared sales and wages expenses year to year:

<img width="1586" height="992" alt="summer_financial_comparison" src="https://github.com/user-attachments/assets/a824ab14-c50f-4d0f-97d5-6790a68ee32d" />


**Across the summer months (June, July & August), the coffeehouse saw a 10% increase in revenue and a 12% decrease in wages paid compared to the same period last year.**

I believe ongoing updates and similar operational analysis will aid in providing operational strategy for managerial staff within the organization regarding hours of operation. If I were to do this project again, I would:

- Track higher granularity labor hour data to calculate an accurate "cost per labor hour" measure
- Factor in holidays, promotions, or specials to analyze their impact on summer traffic
- Use community survey and feedback data to ensure the changes reflect what the customers want from the coffeehouse


## Limitations

The analysis was done with limited access to labor data, only monthly summaries from the accounting department's profit and loss reports. It also included periods of temporary closures, extended hours for events, or other possible exceptions that could have skewed the data or the analysis of it.
