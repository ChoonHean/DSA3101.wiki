## How can we predict demand for customized products accurately?

**Data and analysis:** We used product metadata and customer review datasets, with review count acting as a proxy for demand. Key features include average rating, sentiment score, and lag features capturing demand from past quarters. A Random Forest regression model was trained after data cleaning and encoding. WAPE was used to evaluate the model's effectiveness.

**Key insight:** The lag feature was the most important predictor, indicating that strong early interest helps forecast future demand. However the WAPE score showed limited overall accuracy. This suggests that current features may not fully capture the factors influencing demand, and incorporating actual sales data or product-specific variables could improve model performance.

**Business impact:** To improve accuracy, the model should be regularly retrained with recent sales data, allowing it to adapt to evolving demand patterns and capture time-based trends through updated input features.
