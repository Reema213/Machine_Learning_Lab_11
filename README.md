# Machine_Learning_Lab_11
### Final Questions
#### Answer the following questions:

1. Why is this an unsupervised learning problem?
   
    Because the dataset has no target/label column telling us which group each customer belongs to. We are discovering           hidden patterns in the data without any prior guidance.
---    
2. Why did we remove the CUST_ID column?
   
      It's just an identifier (like a name), not a behavioral feature. Including it would confuse the algorithm since it           carries no meaningful information about customer behavior.
---    
3. Which columns had missing values?
   
      MINIMUM_PAYMENTS: 313 missing values
      CREDIT_LIMIT: 1 missing value
---    
4. How did you handle the missing values?
   
     We used mean imputation replacing each missing value with the average of that column. This avoids losing rows while          keeping the distribution stable.
---    
5. Why is scaling important before applying K-Means?

    K-Means uses Euclidean distance to measure similarity. If one feature has values in the thousands like BALANCE and           another is between 0 and 1 like PURCHASES_FREQUENCY, the large-valued feature will dominate the distance calculation          unfairly. Scaling puts all features on an equal footing.
--- 
6. Which K value did you choose? Explain your answer using the elbow method and silhouette score.
   
     K = 3 was chosen because:
     The elbow curve shows the biggest drop before K=3, after which inertia decreases more slowly. The silhouette score is        highest at K=3 (≈ 0.25), meaning clusters are best separated there. Three segments also make intuitive business sense.
--- 
7. Based on the cluster summary table, describe each customer segment in your own words.
   
    0: Active purchasers. High purchase amounts and purchase frequency, moderate balance, low cash advance. 
    1: Cash-advance users. Very high cash advance, high balance, low purchases. They primarily withdraw cash.
    2: Low-activity customers. Low purchases, low balance, low cash advance. Possibly inactive or occasional users.
--- 
8. Which cluster may represent high-value customers?
   
    Cluster 0. They have the highest purchase amounts, highest purchase frequency, highest number of transactions, and the       highest credit limit. They are the most engaged and profitable customers.
---    
9. Which cluster may represent customers who rely more on cash advance?
    
    Cluster 1: They have by far the highest CASH_ADVANCE amount, highest CASH_ADVANCE_FREQUENCY, and highest                     CASH_ADVANCE_TRX which is the number of cash advance transactions. They barely make purchases.
--- 
10. How can a company use these clusters for marketing strategy?
    
    Cluster 0 (Active purchasers): Offer loyalty rewards, cashback programs, and premium card upgrades to retain them.
    Cluster 1 (Cash-advance users): Offer personal loan products or lower cash advance fees; they may be in financial need.
    Cluster 2 (Low-activity): Send re-engagement campaigns, spending bonuses, or introductory offers to encourage more card      usage.
