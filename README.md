git add README.md# Online Retail II: Sales Analytics

Exploratory analysis of the Online Retail II transaction dataset, examining revenue over time, geographic markets, product contribution and customer purchasing behaviour.

- **Analysis period:** December 2009 to December 2010
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
- **Full report:** [Online_Retail_Data_Analysis_Report.pdf](./Online_Retail_Data_Analysis_Report.pdf)

## Objectives

1. Identify when revenue peaks and how it changes over the period.
2. Determine which markets contribute most to sales.
3. Identify the products with the highest revenue.
4. Measure the share of customers who make repeat purchases.
5. Identify the customers who contribute the most revenue.

## Summary Metrics

| Metric | Value |
|---|---|
| Revenue | $10.27M |
| Units sold | 5.81M |
| Orders (invoices) | 20,951 |
| Customers | 4,312 |
| Products (StockCode) | 4,251 |
| Average order value | $490.28 |

## Key Findings

**Geographic concentration.** The United Kingdom accounts for approximately $8.81M, or 85.8% of total revenue. EIRE, the Netherlands, Germany and France follow, together contributing 9.7%.

**Seasonality.** From December 2009 to August 2010, monthly revenue remained between roughly $550K and $830K. It then increased each month from September and peaked at $1.46M in November 2010, about 2.1 times the January to August average. September to November generated $3.55M, or 37.5% of 2010 revenue.

**Customer retention.** Of 4,312 customers, 2,893 (67.1%) placed more than one order and 1,419 (32.9%) placed one. The most active customer placed 205 orders.

**Product contribution.** The top ten products by revenue include non-merchandise entries ("Manual", "DOTCOM POSTAGE" and "POSTAGE"). Among merchandise, the Regency Cakestand 3 Tier ($169,913) and the White Hanging Heart T-Light Holder ($160,346) lead.

**High-value customers.** Customer IDs 18102, 14646 and 14156 each generated between $196K and $349K in revenue.

**Data coverage.** The dataset begins in December 2009 and ends on 9 December 2010. The 2009 figure covers one month and the December 2010 figure covers nine days, so neither is comparable to a full month.

## Recommendations

- **Seasonal planning:** Align inventory, staffing and fulfilment capacity with the September to November peak.
- **Retention:** Introduce repeat-purchase reminders, loyalty incentives and customer segmentation, and measure incremental impact.
- **Market reporting:** Report the UK separately from international markets, and assess EIRE, the Netherlands, Germany and France on growth and retention.
- **Product classification:** Report non-merchandise entries separately from merchandise so that rankings reflect true product contribution.

## Methodology

| Step | Detail |
|---|---|
| Initial dataset | 525,461 rows, 8 columns |
| Duplicates | 6,865 rows removed |
| Missing descriptions | Records removed |
| Missing customer IDs | Retained for sales analysis, excluded from customer-level analysis |
| Cancellations | 10,182 invoices excluded |
| Invalid values | Non-positive quantities and prices excluded |
| Final sales dataset | 504,730 records |

Revenue is calculated as quantity multiplied by price. Invoice count is used as a proxy for orders. Customer-level analysis covers 4,312 unique customers with valid IDs.

## Repository Structure

```
.
├── data/
├── notebooks/
│   └── online_retail_analysis.ipynb
├── images/
├── Online_Retail_Data_Analysis_Report.pdf
├── requirements.txt
└── README.md
```

## Dataset

The Online Retail II dataset contains transactions for a UK-based online retailer. It is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii). Download the file and place it in the `data/` directory before running the notebook.

## Setup

```bash
git clone https://github.com/<username>/<repository>.git
cd <repository>

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install pandas numpy matplotlib seaborn jupyter openpyxl
jupyter notebook
```

Open `notebooks/online_retail_analysis.ipynb` and run all cells.

## Contact

Your Name
LinkedIn: https://www.linkedin.com/in/your-profile
Email: your.email@example.com
