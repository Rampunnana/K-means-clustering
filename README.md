📁 Dataset Details

The dataset contains 99 countries with these columns:

country – Country name
child_mort – Child mortality rate
exports – Export percentage of GDP
health – Health spending (% of GDP)
imports – Import percentage of GDP
income – Net income per person
inflation – Inflation rate
life_expec – Life expectancy
total_fer – Fertility rate
gdpp – GDP per capita

⚙️ What the Code Does :

1. Import Libraries

Uses:

pandas, numpy → data handling
matplotlib, seaborn → visualization
sklearn → machine learning

2. Load Dataset:

Reads the CSV file and prints:

First 10 rows
Shape (99 rows × 10 columns)
Column names
Missing values (none found ✅)

3. Data Preparation :

Removes non-numeric column (country)
Keeps only numerical features for clustering

4. Feature Scaling :

Uses StandardScaler to normalize data
👉 Important because features have different units (income vs mortality)

5. Elbow Method :

Used to find the optimal number of clusters (K)

⇨ Plots:

X-axis → number of clusters
Y-axis → inertia (error)

The “elbow point” suggests best K value

6. K-Means Clustering :
   
Applies K-Means algorithm
Groups countries into clusters

8. Visualization :

Scatter plots to show clusters
Helps understand:
Rich vs poor countries
High vs low life expectancy
Development levels

🎯 Purpose of This Project :

This type of analysis is used to:

Identify developing vs developed countries
Help governments or NGOs decide:
Where to allocate resources
Which countries need aid
Understand global economic patterns
