# Superstore Sales Analysis | Excel + Power BI

An analysis of a US retail company's orders from 2014 to 2017 to find which products, regions and discount levels drive profit, and where the business loses money. The project covers data cleaning in Excel, pivot-table analysis and a 2-page interactive Power BI dashboard.

## Business Problem
A retail company wants to understand which categories, regions and customers drive profit, and where it is losing money, so it can protect its margin while growing sales.

## Dataset
- Sample Superstore dataset (Kaggle): 9,994 order lines, 21 columns, orders from 2014 to 2017
- Source: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## Tools Used
- **Excel:** data cleaning, helper columns, pivot tables
- **Power BI:** data model, date table, DAX measures, interactive dashboard

## Business Questions
1. How have sales and profit changed year by year?
2. Which categories and sub-categories make or lose money?
3. Do discounts help or hurt profit?
4. Which regions perform best and worst?
5. Which customer segments are most valuable?
6. Which months are strongest (seasonality)?

## Data Cleaning
- Converted the data into an Excel Table and checked that dates, sales, profit and discount were stored with the right data types
- Checked for duplicate rows and blank cells. Result: no duplicates or blanks found
- Added helper columns: Order Year, Order Month, Month Number, Shipping Days, Profit Margin %, Discount Band
- The original raw file was kept unchanged; all work was done on a copy

## Dashboard Preview
### Page 1: Sales Overview
![Sales Overview](https://github.com/Siddharth04-data/superstore-sales-analysis/blob/main/images/sales_overview.png)

### Page 2: Profit Deep-Dive
![Profit Deep-Dive](https://github.com/Siddharth04-data/superstore-sales-analysis/blob/main/images/profit_overview.png)

## Key Numbers
| Total Sales | Total Profit | Profit Margin |
|---|---|---|
| $2,297,200.86 | $286,397.02 | 12.47% |

## Key Insights
| # | Finding (with a number) | Why it matters | Recommendation |
|---|---|---|---|
| 1 | Sales grew 51% from 2014 to 2017 ($484K to $733K) and profit grew 89% ($49.5K to $93.4K); margin rose from 10.2% to 12.7%. In 2017 profit grew 14% while sales grew 20%, and margin slipped from 13.4% in 2016. | The business is growing and more profitable, but profit growth fell behind sales growth in the latest year. | Track margin next to sales every year, and check what changed in 2017 (discount levels, product mix). |
| 2 | Furniture is 32% of sales but only 6% of profit (margin 2.5%). Technology earns a 17.4% margin and 51% of profit from 36% of sales; Office Supplies earns 17.0%. | Growing Furniture sales adds revenue but very little profit. | Focus promotions on Technology and Office Supplies, and review pricing and costs in Furniture. |
| 3 | Three sub-categories lose money: Tables (-$17.7K, margin -8.6%), Bookcases (-$3.5K) and Supplies (-$1.2K). Together they lost $22.4K on $368.5K of sales (16% of all sales). Copiers (37.2% margin) and Accessories (25.1%) are the most profitable. | A sixth of sales produces a net loss, so fixing it would raise total profit. | Review pricing and discounts on Tables first; reprice or drop loss-making items, and promote Copiers and Accessories. |
| 4 | Orders with no discount earned $321.0K profit, more than the company's total profit of $286.4K, because discounts above 20% lose money: -$35.8K at 21-40% and -$99.6K above 40% (-$135.4K combined). Above 40%, the average order line has a margin of -108.9%. | Deep discounts erase profit and cost more than they bring in. | Cap discounts at 20%, or require approval above it, and check which products get the deepest discounts. |
| 5 | Central makes 21.8% of sales but only 13.9% of profit, with a margin of 7.9% compared with 14.9% in the West and 13.5% in the East. | Sales volume hides a weak region that pulls down the company margin. | Review discounting and product mix in Central, and compare them with the West. |
| 6 | September, November and December bring 42.9% of total sales. November ($352K) is about 5.9 times February ($60K), and its margin (10.1%) is below the overall 12.5%. | Sales are seasonal, and the busiest month earns a lower margin. | Plan stock and staffing for September to December, and check whether November discounts reduce profit. |

## Recommendations
- Cap discounts at 20% or require approval above it
- Review pricing and discounts on Tables, Bookcases and Supplies
- Prioritise Technology and Office Supplies (especially Copiers and Accessories) in promotions
- Investigate discounting and product mix in the Central region
- Plan inventory and staffing for September to December
- Track profit margin alongside sales every year

## Supporting Results

**By year**
| Year | Sales | Profit | Margin |
|---|---|---|---|
| 2014 | $484,247.50 | $49,543.97 | 10.2% |
| 2015 | $470,532.51 | $61,618.60 | 13.1% |
| 2016 | $609,205.60 | $81,795.17 | 13.4% |
| 2017 | $733,215.26 | $93,439.27 | 12.7% |

**By category**
| Category | Sales | Profit | Margin |
|---|---|---|---|
| Furniture | $741,999.80 | $18,451.27 | 2.5% |
| Office Supplies | $719,047.03 | $122,490.80 | 17.0% |
| Technology | $836,154.03 | $145,454.95 | 17.4% |

**Selected sub-categories**
| Sub-category | Sales | Profit | Margin |
|---|---|---|---|
| Tables | $206,965.53 | -$17,725.48 | -8.6% |
| Bookcases | $114,880.00 | -$3,472.56 | -3.0% |
| Supplies | $46,673.54 | -$1,189.10 | -2.5% |
| Copiers | $149,528.03 | $55,617.82 | 37.2% |
| Phones | $330,007.05 | $44,515.73 | 13.5% |
| Accessories | $167,380.32 | $41,936.64 | 25.1% |

**By region**
| Region | Sales | Profit | Margin |
|---|---|---|---|
| West | $725,457.82 | $108,418.45 | 14.9% |
| East | $678,781.24 | $91,522.78 | 13.5% |
| Central | $501,239.89 | $39,706.36 | 7.9% |
| South | $391,721.91 | $46,749.43 | 11.9% |

**By customer segment**
| Segment | Sales | Profit | Margin |
|---|---|---|---|
| Consumer | $1,161,401.34 | $134,119.21 | 11.6% |
| Corporate | $706,146.37 | $91,979.13 | 13.0% |
| Home Office | $429,653.15 | $60,298.68 | 14.0% |

**By discount band**
| Discount | Total Profit | Average margin per order line |
|---|---|---|
| No discount | $320,987.60 | 34.02% |
| 1-20% | $100,785.47 | 17.44% |
| 21-40% | -$35,817.47 | -16.69% |
| Above 40% | -$99,558.59 | -108.90% |

## Metric Definitions
- **Profit margin** = total profit divided by total sales. Margins are not averaged across order lines, because averaging percentages gives misleading results (for example, Central averages -10.4% per order line, but is profitable overall at 7.9%).
- **Discount band margin** is the average margin per order line, shown only for the discount comparison.
- **Monthly figures** combine all four years.

## Limitations and Next Steps
- The data has no cost or shipping-cost information, so the analysis uses profit as given
- Findings show patterns, not proven causes; for example, discounts above 20% go with losses, but other factors may also play a part
- Next steps: repeat the analysis in SQL, add a sales forecast, and test discount caps on a sample of orders

## Project Files
- `data/raw/` - original dataset (unchanged)
- `data/cleaned/` - cleaned Excel file
- `excel/` - pivot tables workbook
- `powerbi/` - Power BI file (.pbix)
- `images/` - dashboard screenshots

## About Me
Siddharth Joshi | https://www.linkedin.com/in/siddharth-joshi-63ab40442 | siddharthjoshi0495@gmail.com
