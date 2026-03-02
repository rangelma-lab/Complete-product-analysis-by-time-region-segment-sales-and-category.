Vanish collects thousands of data points on the sales of all its products in different locations throughout the year.
By analyzing this data, it's possible to understand the flow and trends of sales, allowing for more precise analysis by region,
segment, or specific product over different time periods. This enables the estimation of future sales behavior in different
categories, prediction of sharp increases or decreases in profits, the elimination of underperforming products, and the 
identification of areas that require greater attention to increase sales.

This study examines data from thousands of Vanish brand products. Each product is described by its characteristics,
presentation format, brand, segment, region, total units sold, and total sales value, among other attributes. Tools such as 
SQL, Python, and Power BI will be used for this analysis to process and model the information, and to draw conclusions that
will allow for more informed decision-making.

Conclusion
The Mexico region contributes the highest total value at 5.52M, positioning itself as the company's main market. Meanwhile, 
Area 4 has the lowest total value at 677K, highlighting an opportunity for improvement or strategic rethinking.
• The bleach segment, particularly in liquid format, is the main revenue generator, with products like Blancatel Concentrated
3750ML and Cloralex El Rendidor 2L standing out. In contrast, segments such as "others" and "sanitizer" show poor performance,
as does the baby clothing category, which had a limited presence and low profitability. Specifically, the products representing
the lowest revenue are Cloralex Citrus Freshness Botplast 950ML and Cloralex El Rendidor Liquid BP 950ML + Pinol Citrus 
Origin BP, with values ​​of 0.00 and 0.01 respectively.
• Time-series analysis shows that June was the peak month for profit in both 2022 and 2023; however, the highest sales 
volume was recorded in July 2022 and January 2023.
•Segmentation using K-Means allowed for the identification of strategic product groups. Group 2 comprises the most profitable
and exclusive products for Scanning Mexico. Group 3 includes products with lower profitability. Group 1 exhibits intermediate
profitability and is absent from the strongest region.
Overall, the analysis demonstrates that profits are highly concentrated in one region and in specific segments, representing both a strength and a strategic risk due to market dependence.
• A regression model was applied to predict total units sold, based on total sales value, region, and segment. The model
yielded an R² of 0.808, indicating that 80.8% of the variability in the dependent variable is explained by the included
variables. This demonstrates a significant relationship between the analyzed business factors and profit performance.
• A region-segmented ARIMA model was applied, specifically analyzing the case of Area 1. The optimal parameters found were:
p = 8, d = 2, q = 0.
• The model presented an RMSE of 888.94% and a MAPE of 8.09%, indicating a good level of predictive accuracy.
• The forecast suggests a general upward trend in profits over the next two months. However, this growth will not be linear 
or constant week after week, as it will be influenced by sales fluctuations, with some weeks showing higher performance and 
others showing lower activity. This confirms that the performance is driven by operational and seasonal variations rather 
than uniform growth.
