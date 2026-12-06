# CodeAlpha_DataVisualization
# CodeAlpha Data Analytics Internship - Task 3: Data Visualization

Dataset: Amazon Fine Food Reviews (Kaggle, by SNAP), random sample of 50,000 reviews from 568,454.

![Dashboard](dashboard.png)

## What's inside
- Rating distribution with percentage labels
- Review volume and average rating by year
- Review length by rating
- Word clouds for 5-star and 1-star reviews
- Top 10 most-reviewed products and their average ratings
- Helpfulness analysis by star rating
- A combined dashboard and a data story with recommendations

## Key findings
- 64% of reviews are 5-star, but the average rating fell from about 4.55 (2005) to about 4.14 (2012) while review volume grew every year
- 3-star reviews are the longest (about 94 words) and 5-star reviews the shortest (about 74)
- 5-star reviews use words like "love" and "enjoy", while 1-star reviews mention "bad", "return" and "smell"
- Among the top 10 most-reviewed products, average ratings range from 3.82 to 4.81, and two fall below 4.0
- The helpful-vote ratio rises from about 0.54 for 1-star reviews to about 0.83 for 5-star reviews

## Recommendations
- Read 1 to 3 star reviews first, since they are longer and more detailed
- Monitor the yearly rating trend to catch quality drops early
- Track high-volume products with below-average ratings
- Do not rely on helpful votes alone to find problems, because negative reviews may be under-surfaced

## Tools
Python, pandas, matplotlib, seaborn, wordcloud

## Files
- Visualization_project.ipynb: full notebook
- dashboard.png: dashboard image

## Dataset
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
