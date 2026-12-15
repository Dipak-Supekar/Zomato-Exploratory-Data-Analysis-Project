# Zomato Exploratory Data Analysis (EDA) Project

## Project Overview
This project explores a Zomato restaurant dataset using Python. The analysis focuses on restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people.

The goal is to identify patterns and insights through data cleaning, statistical analysis, and visualizations.

## Objectives
- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Check missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and cost.
- Explore the relationship between ratings, votes, and online ordering.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview
The dataset contains **148 rows and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
The following data-cleaning steps were performed:

- Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
- Standardized column names to lowercase.
- Renamed the cost column to `approx_cost`.
- Checked missing values.
- Checked duplicate records.

**Data Quality Results:**
- Total records: 148
- Total columns: 7
- Missing values: 0
- Duplicate records: 0

## Exploratory Data Analysis (EDA)

The project explores the following 10 questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

1. **Most Common Restaurant Type:** Dining represents 110 records (74.3%) of the dataset.
2. **Highest Customer Votes:** Dining received the highest total votes (20,363).
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401 votes.
5. **Rating and Votes:** A moderate positive correlation exists between ratings and votes (approximately 0.49).
6. **Highest Average Rating:** Other restaurant categories have the highest average rating of approximately 3.91.
7. **Overall Rating:** The average rating is 3.63, with 3.8 as the most frequent rating.
8. **Highest Average Cost:** Buffet restaurants have the highest average cost for two people (671.43).
9. **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without online ordering (3.49).
10. **Online Ordering Availability:** Dining has the highest number of records without online ordering (77).

## Conclusion

The analysis shows that Dining is the largest restaurant category and receives the highest total customer votes. Buffet restaurants have the highest average cost for two people, while the Other category has the highest average rating.

Table booking is uncommon in the dataset, and restaurants offering online ordering have higher average ratings.

These findings describe the 148 supplied records and should not be generalized to all Zomato restaurants.

---

