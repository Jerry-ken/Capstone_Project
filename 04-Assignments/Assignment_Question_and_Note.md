#Data Science Class Assignments

Name: Oso Kehinde Jeremiah

This document contains my work for the Data Science class (Get Analysis). It covers Python fundamentals, NumPy, Pandas, data visualization and two machine learning assignments.

What Is in This Repository?

1. Questions and Notes: This document contains every assignment question and a short explanation of how I approached each task.
2. Practical-Assignments.ipynb: Contains the Python code for the assignments, with separate headings and cells for each task.
3. Practical-Assignments.html: An HTML version of the completed notebook, allowing the code, outputs and visualisations to be viewed in a browser without opening JupyterLab.

Tools Used

Python, JupyterLab, NumPy, Pandas, Matplotlib, Seaborn, Plotly and Scikit-learn.

Contents

* Part 1: Python Fundamentals (Assignments 1–5 and the WAEC Grading Exercise)
* Part 2: NumPy
* Part 3: Pandas (Assignments 6–9)
* Part 4: Data Visualization (Assignments 10, 11 and 13)
* Part 5: Machine Learning (Assignments A6 and A8)


Part 1: Python Fundamentals

Assignment 1: Strings

Original Notebook: Data Structures.ipynb

Questions

1. Create a string variable containing your full name, with the first, middle and last names separated by spaces.
2. Split the string into a list.
3. Print out your surname.
4. Check whether your surname contains a certain letter.
5. Print the position of that letter in the string.
6. Try checking for other letters.
7. Optional: Use str.format() to print your first name and the length of your first name.

Notes

I stored my full name as one string and used .split() to break it into a list of three names. Items in a list are picked by their position, starting from 0, so the surname is picked using its index.

For the letter check, I used .lower() first so that capital and small letters are treated the same. I then used in to check for a letter and .find() to get its position. .find() returns -1 when the letter is not present.

The last part uses .format() to put the first name and its length into one sentence.

Assignment 2: Data Structures (Letter Frequency)

Original Notebook: DataStructures.ipynb

Question

Write a program that:

1. Accepts a multiline string.
2. Converts all letters to lowercase.
3. Counts the frequency of each letter.
4. Counts only letters from a to z and ignores spaces, numbers, punctuation and other characters.
5. Prints the letters in decreasing order of frequency.

Notes

I used a dictionary where each letter is a key and its count is the value. The program goes through the text one character at a time.

If the character is between a and z, it either adds 1 to the existing count or starts a new count at 1. Everything else is skipped.

At the end, sorted() with reverse=True arranges the letters from the highest count to the lowest.

Assignment 3: Functions

Original Notebook: FUNCTIONS.ipynb

Question

Write a function that prints all prime numbers up to a specified number.

Notes

A prime number is greater than 1 and can only be divided by 1 and itself.

The function goes through every number from 2 up to the limit and tries to divide it by every number smaller than itself. If any of them divides it exactly (remainder 0), the number is not prime and the loop stops.

If none divides it, the number is printed.

Assignment 4: Program Flow (Number Guessing Game)

Original Notebook: ProgramFlow.ipynb

Question

Create a number-guessing game that:

1. Initialises a variable with a number between 1 and 20.
2. Gives the user six chances to guess the number.
3. Tells the user whether the guess is greater or lesser than the chosen number.
4. Tells the user when they guess correctly.

Notes

The computer picks a random number from 1 to 20 using the random module.

A for loop runs six times, once for each chance. After each guess, if, elif and else decide whether to say too high, too low or correct.

When the guess is correct, break ends the loop early. If all six chances are used up without a correct guess, the program prints the secret number.

Assignment 5: Classes and Object-Oriented Programming

Original Notebook: CLASSES AND OOP.ipynb

Question

Extend the existing Point class with two additional methods:

1. __mul__() which allows multiplication between point objects: scalar multiplication and the inner (dot) product.
2. A distance method that calculates the distance between two points using the Euclidean distance formula.

Notes

The Point class stores an x and a y value.

In __mul__, I check what is on the right side of the * operator. If it is another point, the method returns the dot product (x1 times x2, plus y1 times y2), which is a single number.

If it is an ordinary number, it multiplies both x and y by it and returns a new point.

The distance method uses the Euclidean formula, which is the square root of the squared difference in x plus the squared difference in y.

I tested it with the points (3, 4) and (6, 8) and got 5.0.

Extra Exercise: WAEC Grading

Question

Create a grading syntax that runs an automatic grading for any score assigned to it.

Notes

The program uses if, elif and else to turn a score into a grade.

Score	Grade
Below 40	FAIL
40 to 54	PASS
55 to 69	MERIT
70 and above	DISTINCTION

Changing the value of score changes the grade that is printed.


Part 2: NumPy

Original Notebook: Numpy Exercise.ipynb

Questions

1. Import NumPy as np.
2. Create an array of 10 zeros.
3. Create an array of 10 ones.
4. Create an array of 10 fives.
5. Create an array of the integers from 10 to 50.
6. Create an array of all the even integers from 10 to 50.
7. Create a 5 × 5 matrix with values ranging from 0 to 25.
8. Create a 2 × 2 identity matrix.
9. Generate a random number between 0 and 1.
10. Generate an array of 25 random numbers from a standard normal distribution.
11. Create the specified matrix in the notebook.
12. Create an array of 20 linearly spaced points between 0 and 1.

Indexing and Selection

13. Reproduce the specified matrix selections in the notebook.
14. Get the sum of all the values in mat.
15. Calculate the standard deviation of the values in mat.
16. Calculate the sum of all the columns in mat.

Notes

np.zeros() and np.ones() make the arrays of zeros and ones, and multiplying the ones by 5 gives the fives.

np.arange() gives a range of numbers, and its third value is the step, so a step of 2 gives the even numbers.

.reshape() turns a flat range into a matrix. np.eye() makes the identity matrix, np.random.rand() gives random numbers between 0 and 1, and np.random.randn() gives numbers from the standard normal distribution.

np.linspace() spreads a chosen number of points evenly between two values.

For selection, mat[row, column] picks values, and a colon means “all”. For example, mat[4, :] is the whole last row.

.sum() and .std() give the total and the standard deviation, and axis=0 makes .sum() work down each column.



Part 3: Pandas

Assignment 6: COVID-19 Data Analysis

Original Notebook: DSA2020-PandasTutorial.ipynb
Dataset: covidset.csv

Questions

1. Find the number of rows and columns in the dataset.
2. Find the number of columns.
3. Find the number of countries reported in the dataset.
4. Specify the countries captured in the data.
5. Find the number of continents.
6. Identify the countries included under the continent named Other.
7. Find how many African countries are in the dataset.
8. Identify the African country with the highest total cases in June.
9. Find when Uganda registered its first COVID-19 case.
10. Find how many countries have zero deaths up to date.
11. Which continent had the highest number of deaths in March?
12. Which African country registered the first case?
13. In which month were the most cases reported?
14. Is there a relationship between cases in America and cases in Asia?
15. Which European country has the highest frequency in the number of deaths reported?
16. Which country had the lowest average daily reported cases in March?
17. On average, how many cases were registered in Asia and Africa from March to June?
18. Introduce a new column called Region for the African countries, using the provided African regions reference.
19. Which region had the highest number of registered cases over time?
20. Which region registered a drop in cases over time?

Notes

I first converted the date column to datetime and made a month column from it, because many of the questions are about a particular month.

.shape answers the rows and columns questions, and .nunique() and .unique() count and list countries and continents.

Most of the other questions follow the same pattern: filter the rows I need (for example, only Africa, or only March), then use groupby() with sum() or mean(), and finish with idxmax() or idxmin() to get the name of the highest or lowest group.

For question 14, I put the daily cases of each continent side by side and used .corr() to check the relationship between America and Asia.

For question 18, I wrote a dictionary of African countries grouped into North, West, East, Central and Southern Africa, then used .map() to create the Region column. Questions 19 and 20 use that new column.

Assignment 7: Arise Application Challenge

Original Notebook: arise_application.ipynb
Dataset: application_data.csv (loan data)

Questions

1. Convert applicationDate, repaymentDueDate and repaymentPaidDate into datetime formats.
2. Find the number of unique data types in the dataset.
3. Calculate the average loan amount, interest rate and term days. Round to two decimal places.
4. Create a new column called dateDifference, containing the number of days between the repayment date and the repayment due date.
5. Count the loans paid more than three days late.
6. Group the dataset by TermDays.
7. Calculate the mean loan amount and standard deviation of loan amount for each term.
8. Find the mean loan amount for 30-day loans.
9. Find the standard deviation of loan amount for 90-day loans.
10. Calculate the average number of days late for loans grouped by the week in which the application was made.
11. Find the average number of days late for loans applied for in the second week of the year.

Notes

pd.to_datetime() converts the date columns so that dates can be subtracted from each other.

Subtracting the due date from the paid date and taking .dt.days gives the number of days late. A positive number means the loan was paid late. I counted the loans where this number is more than 3.

Grouping by TermDays and using .agg(["mean", "std"]) gives the mean and standard deviation of the loan amount for each term in one table. I then picked out the 30-day and 90-day values from it.

For the weekly questions, I took the week number from the application date with .dt.isocalendar().week, then grouped by it.

Assignment 8: SF Salaries Analysis

Original Notebook: SF Salaries Exercise.ipynb
Dataset: Salaries.csv

Questions

1. Import Pandas.
2. Read Salaries.csv into a DataFrame called sal.
3. Check the head of the DataFrame.
4. Use .info() to find the number of entries.
5. Find the average BasePay.
6. Find the highest OvertimePay.
7. Find the job title of JOSEPH DRISCOLL.
8. Find how much JOSEPH DRISCOLL earns, including benefits.
9. Find the highest-paid person, including benefits.
10. Find the lowest-paid person, including benefits.
11. Calculate the average BasePay of employees for each year from 2011 to 2014.
12. Find the number of unique job titles.
13. Find the five most common job titles.
14. Find the number of job titles represented by only one person in 2013.
15. Find how many people have the word Chief in their job title.
16. Bonus: Investigate whether there is a correlation between the length of a job title and salary.

Notes

.mean() and .max() answer the average and highest value questions.

To find one person, I filtered with sal["EmployeeName"] == "JOSEPH DRISCOLL".

idxmax() and idxmin() find the row of the highest and lowest paid person.

value_counts() counts how many times each job title appears, and .head(5) keeps the top five.

For the word Chief, I used .str.contains() and ignored upper or lower case.

For the bonus, I created a column holding the length of each job title and checked its correlation with total pay.

Assignment 9: Ecommerce Purchases Analysis

Original Notebook: Ecommerce Purchases class exercise.ipynb
Dataset: Ecommerce Purchases

Questions

1. Import Pandas and read the Ecommerce Purchases CSV file into a DataFrame called ecom.
2. Check the head of the DataFrame.
3. Find the number of rows and columns.
4. Calculate the average purchase price.
5. Find the highest and lowest purchase prices.
6. Find how many people selected English (en) as their website language.
7. Find how many people have the job title Lawyer.
8. Count the purchases made during AM and PM.
9. Find the five most common job titles.
10. Find the purchase price for the transaction from Lot “90 WT”.
11. Find the email address associated with the specified credit card number.
12. Count the American Express users who made purchases above $95.
13. Count the credit cards expiring in 2025.
14. Find the five most popular email providers.

Notes

Most of this assignment is filtering a column and counting what is left.

For example, English users are counted by checking where Language equals “en” and summing the matches.

The AM and PM question is answered with value_counts().

For American Express users above $95, I combined two conditions with &.

The card expiry date is stored as text like “07/25”, so I took the last two characters and checked if they equal “25”.

For the email providers, I split each email at the @ sign and kept the second part, then counted the most common ones.


Part 4: Data Visualization

Assignment 10: Matplotlib

Original Notebook: Matplotlib Exercises.ipynb

Questions

Recreate four plots using Matplotlib:

1. Create a figure using plt.figure(), add an axis with add_axes(), plot (x, y) and add the appropriate labels and title.
2. Create a figure containing two axes, ax1 and ax2, and plot (x, y) on both.
3. Create a figure with two axes and recreate the specified plot using x, y and z, including the required axis limits.
4. Use plt.subplots(nrows=1, ncols=2) to create two plots, plot (x, y) and (x, z), and experiment with line width, style and figure size.

Notes

For all four plots, x is the numbers from 0 to 99, y is x times 2 and z is x squared.

In add_axes(), the four numbers set the left position, bottom position, width and height of the axis as a fraction of the figure.

Putting a smaller axis inside a bigger one gives the “plot inside a plot” effect in plots 2 and 3, where set_xlim() and set_ylim() zoom into one part.

In plot 4, plt.subplots() gives a figure with two axes side by side, and lw and ls change the line width and the line style.

plt.tight_layout() stops the plots from overlapping.

Assignment 11: Pandas Data Visualization

Original Notebook: Pandas Data Visualization Exercise.ipynb

Questions

Using the df3 DataFrame:

1. Recreate a scatter plot of column b against column a, matching the specified colour, point size and figure size.
2. Create a histogram of column a.
3. Apply the ggplot style and recreate the histogram with more bins.
4. Create a boxplot comparing columns a and b.
5. Create a KDE plot of column d.
6. Increase the line width and make the line style dashed.
7. Create an area plot of all columns using the first 30 rows.
8. Bonus: Display the legend outside the plot instead of allowing it to overlap the chart.

Notes

Pandas can draw plots directly from a DataFrame, for example df3.plot.scatter(), .plot.hist(), .plot.box() and .plot.kde().

The s option sets the point size and figsize sets the size of the figure.

plt.style.use("ggplot") changes the look of every plot after it.

For the area plot, .iloc[0:30] takes only the first 30 rows.

For the bonus, plt.legend() with bbox_to_anchor moves the legend outside the chart.

Assignment 13: Choropleth Maps

Original Notebook: Choropleth Maps Exercise.ipynb
Datasets: 2014_World_Power_Consumption, 2012_Election_Data

Questions

World Choropleth

1. Import Pandas.
2. Read the 2014_World_Power_Consumption CSV file.
3. Check the head of the DataFrame.
4. Create a choropleth map showing power consumption by country.

USA Choropleth

5. Import the 2012_Election_Data CSV file.
6. Check the head of the DataFrame.
7. Create a map displaying the Voting-Age Population (VAP) by state.

Notes

I used Plotly Express for both maps.

In px.choropleth(), locations is the column with the place names, locationmode tells Plotly how to read them (country names for the world map, state abbreviations for the USA map) and color is the column that decides how dark each place is shaded.

For the USA map, scope="usa" zooms the map into the United States.


Part 5: Machine Learning

Assignment A6: Cleaning and Feature Engineering

Week: 11
Marks: 20 points
Dataset: Titanic (Titanic-Dataset.csv)

Questions

Submit a notebook that:

1. Loads the dataset and profiles data types and missing values.
2. Handles missing values and explains the decisions.
3. Creates at least two engineered features.
4. Applies at least one scaler (Min-Max or Standard Scaler).
5. Ends with five bullet-point insights.

Notes

When I checked the missing values, three columns had problems:

* Age: 177 missing values.
* Cabin: 687 missing values.
* Embarked: 2 missing values.

How I handled the missing values:

* Age: Filled with the median. The median is not pulled by a few very old or very young passengers.
* Embarked: Only 2 values were missing, so I filled them with the most common port.
* Cabin: Most of the values were missing, so I dropped the column.

Feature Engineering

For the new features, I made:

* family_size: Siblings or spouse, plus parents or children, plus the passenger.
* is_alone: 1 if the family size is 1.

I used the Min-Max scaler on Age and Fare so that both are between 0 and 1.

Survival Rates from the Dataset

Group	Survival Rate
Female	About 74%
Male	About 19%
First class	About 63%
Third class	About 24%
Travelling alone	About 30%
Not travelling alone	About 51%

Key Insights

* Women survived at a much higher rate than men.
* First-class passengers survived more than third-class passengers.
* Age had many missing values, so the median was used to fill them.
* Passengers travelling alone survived less than those with small families.
* Fare was scaled to 0–1 so large fares do not dominate models later.

Assignment A8: Classification Report

Weeks: 13–14
Marks: 25 points
Dataset: Heart (heart.csv)

Questions

1. Create a class balance chart.
2. Compare Logistic Regression and Random Forest.
3. Evaluate using precision, recall, F1-score and a confusion matrix.
4. Recommend one model and explain why.
5. Write a paragraph discussing ethics or limitations.

Notes

I started by plotting how many patients are in each class. Then I split the data into training and test sets and trained both models.

Logistic Regression works better with scaled data, so I used the Standard Scaler for it. Random Forest does not need scaling.

My first run gave Random Forest a perfect score of 1.00 on everything. That was suspicious, so I checked the data and found duplicate rows.

When the same patient appears in both the training and test sets, the model can simply remember the patient instead of learning. After running drop_duplicates() and training again, the results were more realistic. The test set then had 61 patients.

Model Evaluation Results

Disease Class (1)	Logistic Regression	Random Forest
Precision	0.80	0.76
Recall	0.85	0.79
F1-score	0.82	0.78
Patients with the disease that were missed	5	7

Recommended Model: Logistic Regression

Logistic Regression had the higher recall, precision and F1-score for the disease class. It also missed fewer patients who actually have heart disease (5 against 7).

In a medical problem, missing a sick patient is worse than a false alarm, so recall matters the most. It is also simpler and easier to explain than Random Forest.

Ethics and Limitations

The test set is small (61 patients), so the results could change with different data, and the gap between the two models may be partly down to chance.

The duplicate rows were removed to avoid data leakage. The dataset may not represent all groups of people, so the model could be less accurate for some of them.

The model should only support a doctor’s decision and never replace it, and patient data must be kept private.