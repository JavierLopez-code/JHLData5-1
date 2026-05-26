Will the Customer Accept the Coupon?


Problem

This data comes from the UCI Machine Learning repository and was collected via a survey on Amazon Mechanical Turk. The survey describes different driving scenarios including the destination, current time, weather, and passenger, and then asks the person whether he will accept the coupon if he is the driver. Answers that the user will drive there right away or later before the coupon expires are labeled as Y = 1, and answers "no, I do not want the coupon" are labeled as Y = 0. There are five different types of coupons: less expensive restaurants (under $20), coffee houses, carry out & take away, bar, and more expensive restaurants ($20 - $50).

The goal of this project is to use visualizations and probability distributions to distinguish between customers who accepted a driving coupon versus those who did not.


Notebook

Full analysis and code: JLHData5-1.ipynb https://github.com/JavierLopez-code/JHLData5-1/blob/main/JLHData5-1.ipynb



Data

The file coupons.csv contains 12,684 driving scenarios with 26 attributes covering user attributes, contextual attributes, and coupon attributes. The target variable Y is binary. The overall acceptance rate in the dataset is 56.8%.


Data Cleaning

The 'car' column is dropped because more than 99% of its values are missing, so it does not provide useful information for the analysis. The column 'toCoupon_GEQ5min' is also dropped since it has a single value and does not provide any information.

For the remaining columns with missing values (Bar, CoffeeHouse, CarryAway, RestaurantLessThan20, Restaurant20To50), missing values are filled with the mode of each column since the percentage of nulls is low (less than 2%).

Duplicate rows are not removed: given the nature of the data source, it is plausible that multiple respondents share the exact same combination of attributes, so duplicates are not necessarily errors. Outlier detection is also not performed: the dataset is almost entirely categorical, and the concept of an outlier does not meaningfully apply to this type of variable.


Approach

Two decisions shaped the analysis.

First, I decided to break the analysis down by coupon type, since the overall acceptance rate differs significantly across categories and the drivers may not be the same in all cases.

Second, since most of the dataset consists of categorical variables, traditional correlation heatmaps are not a reliable measure of relevance: for nominal variables (those without a natural order), the value depends on the arbitrary order of the encoding. Instead, I used the range of acceptance rates (maximum minus minimum) across the categories of each variable, expressed in percentage points and filtering out groups with fewer than 30 observations to avoid amplifying noise. This metric directly answers the question: how much does the probability of acceptance change when moving between the values of this variable?

For each coupon type, variables are ranked by how strongly they discriminate acceptance.


Findings

Coupon acceptance is not driven by a single predictor, but rather by the interaction between coupon type and driver profile. No individual variable, taken in isolation, clearly explains why some drivers accept while others reject: the signal emerges only when several dimensions are combined.

Occupation emerged as one of the most consistent discriminators, appearing among the two most relevant variables in four out of the five coupon types.

The occupation-by-coupon-type heatmap captures the central finding: there is no single target audience, but several. The Carry out & Take away coupon is highly accepted across all occupations, and the Restaurant(<20) coupon is also broadly accepted, with the exception of Building & Grounds Cleaning & Maintenance. These behave as low-risk, broad-appeal offers. In contrast, Bar and Restaurant(20-50) are selective and only resonate with specific occupational profiles.

For the Bar coupon in particular, a clear affinity also emerges with the driver's prior bar attendance frequency — an intuitive pattern, but one that quantifies the effect.


Recommendations

These results suggest that the optimal coupon delivery strategy should be differentiated by offer type. Practical food coupons (Carry out & Take away and Restaurant(<20)) can be distributed broadly. The Bar coupon would benefit from segmentation based on the driver's prior bar visit frequency.


Next steps

The same approach can be applied to the other variables that ranked high for each coupon type in the discrimination analysis, reproducing the per-coupon visualizations on those variables to extend the segmentation guidance.
