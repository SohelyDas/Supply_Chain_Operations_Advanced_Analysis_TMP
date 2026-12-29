# Supply-Chain Operations Dataset for Advanced Analysis
**Author:** Sohely Das | The Manhattan Project

## Problem statement
Analyze sales, procurement, customer and supplier performance using a validated multi-table relational EDA.

## Workflow
Audit, many-to-one joins, derived features, univariate, bivariate, multivariate and temporal analysis, statistical hypotheses, recommendations. Sales and procurement stay at distinct grains; product-level aggregation prevents double counting.

## Actual findings
- 20,000 sales lines, 16,980 completed, 2,000 procurement orders, 200 products, 500 customers and 100 suppliers.
- Completed order value: 13,203,375.06; gross profit: 4,774,225.84; weighted margin: 36.16% (source units).
- All-order median profit: 240.47; loss order share: 7.92%; discount exceeding implied list margin: 7.92%.
- Top ten SKUs account for 11.42% of completed gross profit.
- Procurement spend: 915,533.47; late POs: 61.70%; preferred suppliers: 46.00%.
- Completed shipment date-late rate: 79.66%; highest mode: Economy (80.09%).
- Highest completed order value segment: B2C; highest PO spend category: Food; highest loss-rate discount band: >20%.
- Peak completed order value among interior months: 2023-05 (446,409.58).
- 7,345 sales rows precede product launch; excluded from lifecycle-only analysis. All discontinuation dates are missing; 21 suppliers have unknown certification.

## Hypothesis testing
- Discount vs order profit: effect -0.242, Holm p 1.47e-263; evidence of association.
- Discount vs gross margin: effect -0.198, Holm p 1.61e-175; evidence of association.
- Carrier vs late shipment: effect 0.024, Holm p 0.227; no significant association at 5%.
- Certification vs procurement lateness: effect 0.039, Holm p 1; no significant association at 5%.
- Historical supplier reliability vs PO variance: effect 0.050, Holm p 1; no significant association at 5%.
- Master cost vs selling price: effect -0.021, Holm p 1; no significant association at 5%.
- Shipping mode vs late shipment: effect 0.007, Holm p 1; no significant association at 5%.
- Discount band vs order status: effect 0.008, Holm p 1; no significant association at 5%.

## Recommendations
1. Review discount policy by category and cost tier, beginning with >20% discounts; audit loss-making SKUs against actual contribution margin and test promotion uplift before changing prices.
2. Investigate shipment timing for Economy, controlling for destination, carrier and order mix. Validate scheduled versus actual shipment dates separately from delivery arrival.
3. Prioritize sourcing review for Food, measuring actual supplier variance, sample counts, certification evidence, and procurement cost. Do not attribute sales profit to a supplier without traceable material flows.
4. Focus retention and service improvements on segments with strong completed revenue and margin, not raw order counts alone.
5. Use interior-month trends for capacity planning; collect complete calendar, inventory and demand exposure data before claiming seasonality or product decline.
6. Repair pre-launch records, verify location labels and gather supplier coordinates. Audit privacy/permission before publishing customer master data publicly.

## Limitations
No supplier geolocation means true inter-hub distance is unavailable. Customer country/city/coordinates appear inconsistent and are not validated. No discontinuation dates, inventory levels, production records, actual delivery-arrival timestamp or currency metadata are supplied. Source order total excludes VAT; gross profit excludes other operating costs. Completed order value is a proxy, not verified accounting revenue. Data are academic; tests are exploratory and dependent observations may invalidate naive inference. The p-values printed as 0 indicate numerical underflow, not exactly zero.

## Reproduce
Open Supply_Chain_Operations_Advanced_EDA.ipynb in Google Colab, upload the five original CSVs and data_dictionary.csv, then Run all. Outputs regenerate automatically. Dependencies: pandas, numpy, scipy, matplotlib and seaborn.
