# CodeHub – Coders of Gurgaon

## Project Overview

**CodeHub – Coders of Gurgaon** is a Python-based Data Science project that analyzes a developer social network and its coding communities. The project uses **pure Python and JSON data** to load, clean, explore, and analyze information about users, friendships, and liked developer pages.

The project also implements recommendation features such as **People You May Know** and **Pages You Might Like** using custom recommendation logic.

## Problem Statement

Managing and analyzing a developer social network manually can make it difficult to understand user relationships, identify potential connections, and recommend relevant coding communities.

This project provides a simple data-driven solution using Python to analyze user connections and interests and generate personalized recommendations.

## Features

* Load and explore user data from JSON files
* Analyze users, friendships, and liked coding pages
* Identify and clean incomplete or duplicate data
* Remove users with missing names and inactive users
* Remove duplicate friend entries
* Deduplicate pages and remove pages with missing names
* Find **People You May Know** using mutual friends
* Rank people recommendations based on mutual connections
* Find **Pages You Might Like** based on shared interests
* Calculate similarity scores between users
* Generate personalized page recommendations

## Technologies Used

* Python
* JSON
* Jupyter Notebook

## Python Concepts Used

* Dictionary data structure
* Lists and sets
* For loops
* Conditional statements
* Functions
* Set intersection
* Dictionary operations
* Sorting
* File handling
* JSON data handling
* Recommendation logic

## Data Analysis Approach

The project follows an end-to-end data analysis workflow:

1. **Load Data** – Read user and page information from a JSON file.
2. **Explore Data** – Understand users, friendships, and liked pages.
3. **Clean Data** – Identify and remove incomplete, duplicate, and inactive records.
4. **Analyze Connections** – Examine relationships between users.
5. **Recommend People** – Find potential connections using mutual friends.
6. **Recommend Pages** – Suggest coding communities based on shared interests and similarity scores.

## Recommendation Features

### People You May Know

The system identifies users who are not directly connected but share mutual friends. Recommendations are ranked according to the number of mutual connections.

### Pages You Might Like

The system compares users' liked pages and calculates similarity based on shared interests. Pages liked by users with similar interests can then be recommended to other users.

## How to Run the Project

1. Install Python on your system.
2. Clone this repository.
3. Open the project folder in **VS Code** or **Jupyter Notebook**.
4. Make sure `data.json` is present in the project folder.
5. Open the project notebook.
6. Run the Python cells step by step.
7. Explore the generated user and page recommendations.

## Project Outcome

This project demonstrates how **pure Python** can be used to perform practical data cleaning, social network analysis, and recommendation tasks without using advanced data science libraries such as `pandas`, `NumPy`, or `scikit-learn`.

## Future Improvements

* Add more users and developer communities
* Build a web-based interface
* Improve recommendation algorithms
* Add user-interest visualization
* Use machine learning for advanced recommendations
* Store and process larger datasets

## Author

- **CodeHub – Coders of Gurgaon**
- **Data Science Internship Project**

