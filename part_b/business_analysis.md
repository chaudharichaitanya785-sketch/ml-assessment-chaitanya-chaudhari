B1. Problem Formulation
(a)

The objective is to predict the number of items sold at each store under different promotional strategies.

Target Variable: items_sold
Input Features: store size, location type, promotion type, competition density, temporal features (month, weekend, festival), and other store-related attributes

This is a supervised learning regression problem, since the target variable is continuous (number of items sold). Regression is appropriate because the goal is to predict a numerical outcome rather than classify categories.

(b)

Using total sales revenue as a target variable can be misleading because it is affected by pricing, discounts, and product mix. For instance, high revenue may come from a few expensive items rather than strong customer demand.

In contrast, items_sold (sales volume) directly reflects customer purchasing behavior and the effectiveness of promotions. It provides a clearer measure of demand.

This highlights an important principle in machine learning:
The target variable should closely align with the business objective and should not be distorted by external factors.

(c)

Instead of using a single global model, a better approach would be:

Building separate models for different store segments (urban, semi-urban, rural), or
Using a model with interaction features between store characteristics and promotions

This approach captures differences in customer behavior across locations and improves prediction accuracy.

B2. Data and EDA Strategy
(a)

The data from multiple tables would be combined using appropriate keys:

Transactions joined with store attributes using store_id
Promotion details joined using promotion_type
Calendar data joined using transaction_date

The final dataset would have a grain of one row per store per time period (e.g., day or month).

Before modeling, aggregations would include:

Total items sold per store per period
Average basket size
Promotion-level summaries

This ensures the dataset is structured properly for modeling.

(b)

The following EDA steps would be performed:

Target Distribution (items_sold)
To check for skewness, outliers, and overall distribution
Promotion vs Sales Analysis
To compare performance of different promotions
Time-Based Trends
To analyze seasonality across months, weekends, and festivals
Store-Level Analysis
To compare performance across store sizes and locations

These analyses help identify patterns and guide feature engineering and model selection.

(c)

If 80% of transactions occur without promotions, the model may become biased toward predicting lower sales and may fail to capture the true impact of promotions.

To address this:

Ensure promotion-related features are properly represented
Use balanced sampling or weighting techniques
Carefully evaluate model performance across promotion types

This helps the model learn the effect of promotions more accurately.

B3. Model Evaluation and Deployment
(a)

A time-based split should be used:

Train on earlier data
Test on the most recent data

A random split is inappropriate because it can lead to data leakage, where future information influences past predictions.

Evaluation metrics:

RMSE (Root Mean Squared Error): penalizes larger errors more heavily
MAE (Mean Absolute Error): measures average prediction error

In a business context:

Lower RMSE means fewer large prediction errors
Lower MAE indicates consistent prediction accuracy
(b)

Feature importance can be used to understand why different promotions are recommended for the same store at different times.

For example:

In December, features such as festivals or seasonal demand may increase the effectiveness of loyalty-based promotions
In March, different customer behavior patterns may favor discount-based promotions

By analyzing feature importance along with feature values, the model’s decisions can be explained clearly to the marketing team.

(c)

Deployment process:

Model Saving
Save the trained pipeline using tools such as joblib or pickle
Data Preparation
Each month, new data is processed using the same feature engineering and preprocessing steps
Prediction Generation
The model predicts items_sold for each promotion-store combination
The promotion with the highest predicted sales is selected
Monitoring
Track model performance using RMSE and MAE over time
Monitor for performance degradation due to changing patterns
Retraining
Retrain the model periodically using updated data to maintain accuracy