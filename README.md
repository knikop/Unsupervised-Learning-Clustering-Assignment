# Unsupervised Learning
## Clustering Assignment
### K-Means and Hierarchical Clustering
### Group Assignment (max 3 members) | Due: August 4th, 2026

#### 1. Assignment Overview
In this assignment, your team will apply unsupervised clustering techniques to two distinct real-world scenarios. For each scenario, you will generate a synthetic dataset with meaningful features, apply both K-Means and Hierarchical Clustering, evaluate the results, and interpret what the clusters represent.

#### Assignment structure

#### Part	Scenario	Description
##### Part 1	E-Commerce Customer Segmentation	Generate and cluster online retail customers based on purchasing behavior, spending habits, and engagement metrics.
##### Part 2	Music Streaming User Profiling	Generate and cluster music streaming platform users based on listening habits, genre preferences, and session patterns.
For each part, you must submit a single Jupyter notebook (.ipynb) containing all code, outputs, plots, and markdown explanations. Both notebooks should follow the step-by-step structure outlined in Section 4.

#### 2. Team Composition
•	Maximum 3 members per group. 
•	All members must be listed in the first cell of each notebook
•	Each member should contribute to coding, analysis, AND interpretation
•	Include a brief statement of each member’s contribution at the end of the notebook

#### 3. Dataset Specifications
Part 1: E-Commerce Customer Segmentation
Scenario: You are a data scientist at ShopSmart, an online retail company. Marketing needs to identify natural customer segments to create targeted campaigns. You have no predefined categories — you must discover them from the data.
Generate a DataFrame with at least 5000 customers and the following attributes:
Attribute	Description	Type	Range
annual_income	Customer’s yearly income in $	Continuous	$15K – $150K
spending_score	Internal score based on purchase behavior (1–100)	Integer	1 – 100
purchase_frequency	Number of purchases per year	Integer	1 – 120
avg_order_value	Average dollar amount per order	Continuous	$10 – $500
days_since_last_purchase	Recency: days since the customer’s last order	Integer	0 – 365
website_visits_per_month	Average monthly visits to the website	Integer	0 – 60
items_in_wishlist	Number of items saved in wishlist	Integer	0 – 50
customer_tenure_months	How long the customer has been registered	Integer	1 – 84
Tip: Use numpy.random with different distributions (normal, lognormal, Poisson) to create realistic clusters. Generate 4–5 hidden customer segments and blend them together.
Part 2: Music Streaming User Profiling
Scenario: You are a data analyst at SoundWave, a music streaming platform. The product team wants to understand different listener types to improve personalized playlists and recommendation algorithms. No predefined user categories exist.
Generate a DataFrame with at least 2000 users and the following attributes:

Attribute	Description	Type	Range
daily_listening_minutes	Average daily listening time	Continuous	5 – 300 min
unique_artists_monthly	Number of distinct artists played per month	Integer	1 – 200
songs_skipped_pct	Percentage of songs skipped before 30 seconds	Continuous	0 – 80%
playlists_created	Total number of playlists created by the user	Integer	0 – 50
songs_liked	Total songs marked as “liked”	Integer	0 – 2000
discovery_ratio	Fraction of plays from “Discover” vs user library	Continuous	0.0 – 1.0
sessions_per_week	Average listening sessions per week	Integer	1 – 30
premium_subscriber	1 = premium, 0 = free tier	Binary	0 or 1
account_age_months	How long the user has had an account	Integer	1 – 96
 
#### 4. Required Steps (for EACH Part)
Your Jupyter notebook for each part must include all of the following steps, clearly separated with markdown headers.
Step 1: Data Generation and Exploration
1.	Generate the synthetic dataset using numpy.random with realistic distributions
2.	Convert to a pandas DataFrame with meaningful column names
3.	Display .head(), .describe(), .shape, and .info()
4.	Plot histograms and/or boxplots for all features
5.	Plot a correlation heatmap and discuss highly correlated features
Step 2: Preprocessing
1.	Check for and handle missing values and outliers
2.	Apply StandardScaler — explain WHY scaling is necessary for clustering
3.	Show before/after scaling statistics
Step 3: K-Means Clustering
•	Run the Elbow Method (K = 2 to 10) and plot the inertia curve
•	Run the Silhouette Score for each K and plot the curve
•	Justify your choice of K in a markdown cell (reference both plots)
•	Fit the final K-Means model and display cluster sizes
•	Create a cluster profile table (mean of each feature per cluster)
•	Interpret each cluster — give each cluster a human-readable name (e.g., “High-Value Loyalists”, “Casual Browsers”)
Step 4: Hierarchical Clustering
•	Compute the linkage matrix using Ward’s method
•	Plot the dendrogram and indicate where you would cut the tree
•	Fit AgglomerativeClustering with the chosen number of clusters
•	Create the cluster profile table and interpret each cluster
•	Compare at least 2 different linkage methods (e.g., Ward vs Complete) and discuss the differences
Step 5: PCA Visualization
•	Apply PCA to reduce to 2 dimensions
•	Report the variance explained by PC1 and PC2 and explain what it means
•	Show the feature loadings and interpret what PC1 and PC2 represent
•	Create a scatter plot of PC1 vs PC2 colored by K-Means cluster labels, with centroids marked
Step 6: Comparison and Discussion
•	Compare K-Means vs Hierarchical results: do they agree? Where do they differ?
•	Create a side-by-side PCA scatter plot: K-Means clusters (left) vs Hierarchical clusters (right)
•	Discuss which algorithm produced more interpretable/useful clusters for this scenario
•	Write a final paragraph with business recommendations based on your findings
 
#### 5. Grading Rubric
Criterion	Points	Details
Data generation and exploration	10	Realistic dataset with correct attributes, distributions, and thorough EDA with plots
Preprocessing	10	Proper handling of missing values, clear explanation of why scaling is necessary, before/after comparison
K-Means: Elbow + Silhouette	10	Both methods implemented correctly, both plots included, K choice justified in writing
K-Means: Cluster profiles + interpretation	10	Profile table with means per cluster, human-readable cluster names, meaningful interpretation
Hierarchical: Dendrogram + clustering	10	Dendrogram plotted with cut line, AgglomerativeClustering applied, cluster profiles created
Hierarchical: Linkage comparison	5	At least 2 linkage methods compared with discussion of differences
PCA visualization	10	Variance explained reported and interpreted, loadings shown, scatter plot with cluster colors and centroids
K-Means vs Hierarchical comparison	10	Side-by-side PCA plots, thoughtful comparison of results, discussion of which is better for this scenario
Business recommendations	5	Final paragraph with actionable recommendations tied to the discovered clusters
Code quality and documentation	10	Clean, well-commented code, markdown explanations between sections, no unexplained outputs
Presentation and formatting	5	Professional notebook layout, consistent plot styling, proper axis labels and titles
Team contribution statement	5	Clear statement of each member’s role and contributions
TOTAL (per part)	100	Each part (Part 1 + Part 2) is graded out of 100 points. Final grade = average of both parts.

#### 6. Deliverables
1.	Part1_ShopSmart_Clustering.ipynb — Complete notebook for the e-commerce scenario
2.	Part2_SoundWave_Clustering.ipynb — Complete notebook for the music streaming scenario
3.	Both notebooks must run from top to bottom without errors.

#### 7. Tips for Success
•	Always scale before clustering - this is the most common mistake
•	Don’t just show plots - explain what they tell you in markdown cells
•	Give your clusters real names (not just “Cluster 0”) based on the profile table
•	When comparing K-Means vs Hierarchical, focus on the practical differences, not just numbers
•	Use np.random.seed(42) for reproducibility - your results should be the same every run
•	Think about what a real marketing/product manager would need to know from your analysis
