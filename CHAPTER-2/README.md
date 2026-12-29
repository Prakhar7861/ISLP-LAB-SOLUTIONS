# LAB ANSWERS

## Theoretical

#### Question 1. For each of parts (a) through (d), indicate whether we would generally expect the performance of a flexible statistical learning method to be better or worse than an inflexible method. Justify your answer.
- (a) The sample size n is extremely large, and the number of predictors p is small.
- (b) The number of predictors p is extremely large, and the number
of observations n is small.
- (c) The relationship between the predictors and response is highly
non-linear.
- (d) The variance of the error terms, i.e. σ2 = Var(ε), is extremely
high.

#### Answer 1 : 
- (a) n large, p small: flexible is better. Lots of data lets it learn the real shape without overfitting.
- (b) p large, n small: inflexible is better. A flexible model would overfit with too few observations.
- (c) Highly non-linear relationship: flexible is better. It can bend to follow the true shape.
- (d) Error variance very high: inflexible is better. A flexible model would chase the noise.

#### Question 2. Explain whether each scenario is a classification or regression problem, and indicate whether we are most interested in inference or prediction. Finally, provide n and p.
- (a) We collect a set of data on the top 500 firms in the US. For each
firm we record profit, number of employees, industry and the
CEO salary. We are interested in understanding which factors
affect CEO salary.
- (b) We are considering launching a new product and wish to know
whether it will be a success or a failure. We collect data on 20
similar products that were previously launched. For each product we have recorded whether it was a success or failure, price
charged for the product, marketing budget, competition price,
and ten other variables.
- (c) We are interested in predicting the % change in the USD/Euro
exchange rate in relation to the weekly changes in the world
stock markets. Hence we collect weekly data for all of 2012. For
each week we record the % change in the USD/Euro, the %
change in the US market, the % change in the British market,
and the % change in the German market.

#### Answer 2 :
- (a) Regression, inference, n = 500, p = 3. We want to understand which factors affect CEO salary.
- (b) Classification, prediction, n = 20, p = 13. We want to know if the new product will succeed or fail.
- (c) Regression, prediction, n = 52, p = 3. We want to predict the weekly % change in USD/Euro.


#### Question 3. We now revisit the bias-variance decomposition.
- (a) Provide a sketch of typical (squared) bias, variance, training error, test error, and Bayes (or irreducible) error curves, on a single plot, as we go from less flexible statistical learning methods
towards more flexible approaches. The x-axis should represent
the amount of flexibility in the method, and the y-axis should
represent the values for each curve. There should be five curves.
Make sure to label each one.
- (b) Explain why each of the five curves has the shape displayed in
part (a).

#### Answer 3 : 
- (a) ![Bias - Variance Curves](images/answer3.png)
- (b) Why each curve has its shape:
  - Squared bias falls because a more flexible model can match the true shape better.
  - Variance rises because a more flexible model changes a lot when the training data changes.
  - Training error falls because a flexible model fits the training data, noise included, more and more closely.
  - Test error is U-shaped. It starts high from bias, bottoms out at a sweet spot, then rises again from variance (overfitting).
  - Irreducible error is flat because no model can remove the noise in the data.

#### Question 4. You will now think of some real-life applications for statistical learning.
- (a) Describe three real-life applications in which classification might
be useful. Describe the response, as well as the predictors. Is the
goal of each application inference or prediction? Explain your
answer.
- (b) Describe three real-life applications in which regression might
be useful. Describe the response, as well as the predictors. Is the
goal of each application inference or prediction? Explain your
answer.
- (c) Describe three real-life applications in which cluster analysis
might be useful.

#### Answer 4 : 
- (a) Classification. All three are prediction, since we care about the outcome rather than how each factor affects it.
  - Response: converts to paid or not. Predictors: questionnaire answers.
  - Response: scores above or below 50%. Predictors: test marks, attendance, teacher feedback.
  - Response: rain tomorrow or not. Predictors: season, wind speed, humidity, past week's weather, location.
- (b) Regression.
  - Response: final exam score. Predictors: past marks, attendance. Prediction, since we want to estimate the score.
  - Response: CEO salary. Predictors: education, experience, age, company profit. Inference, since we want to know which factors affect salary.
  - Response: business sales. Predictors: ad spend, stock, repeat customers, online delivery, new competitors. Prediction, since we want to forecast future sales.
- (c) Cluster analysis, no response, just finding groups:
  - Online store customers grouped by purchases and browsing, such as bargain hunters, loyal regulars, and one-time buyers.
  - Employees grouped by check-in times, tickets solved, and manager feedback, such as high performers, steady contributors, and those who may be struggling.
  - Fruits grouped by ripening speed, moisture, and temperature sensitivity, such as fridge fruits and counter fruits.

#### Question 5. What are the advantages and disadvantages of a very flexible (versus a less flexible) approach for regression or classification? Under what circumstances might a more flexible approach be preferred to a less flexible approach? When might a less flexible approach be preferred?

#### Answer 5 : 
-- Advantages of a very flexible approach:
- It can fit complicated, non-linear shapes.
- It has lower bias.

-- Disadvantages of a very flexible approach:
- It overfits, chasing noise instead of the true pattern.
- It has higher variance.
- It needs lots of data.
- It is harder to interpret.

-- A more flexible approach is preferred when:
- n is large and p is small.
- The true relationship is highly non-linear.
- The noise is low.
- The goal is prediction only, not interpretation.

-- A less flexible approach is preferred when:
- n is small or p is large.
- The noise is high.
- The relationship is close to linear.
- The goal is inference, since simple models are easy to interpret.

-- Note: this applies to both regression and classification. The data decides, not the task.

#### Question 6. Describe the differences between a parametric and a non-parametric statistical learning approach. What are the advantages of a parametric approach to regression or classification (as opposed to a nonparametric approach)? What are its disadvantages?

#### Answer 6 :
-- Difference:
- Parametric: assumes a functional form for f, such as linear, then only estimates a fixed set of parameters, like the coefficients.
- Non-parametric: makes no assumption about the form of f, and fits it by staying close to the data points, like K-nearest neighbors.

-- Advantages of parametric:
- Easier to fit, since only a few parameters need estimating.
- Needs much less data.
- Easier to interpret, which helps with inference.
- Lower variance.

-- Disadvantages of parametric:
- The assumed form may be wrong, which adds bias.
- A rigid form can't follow a complicated true shape.
- Making it more flexible by adding parameters risks overfitting.

#### Question 7. The table below provides a training data set containing six observations, three predictors, and one qualitative response variable.

| Obs. | X1 | X2 | X3 | Y     |
|------|----|----|----|-------|
| 1    | 0  | 3  | 0  | Red   |
| 2    | 2  | 0  | 0  | Red   |
| 3    | 0  | 1  | 3  | Red   |
| 4    | 0  | 1  | 2  | Green |
| 5    | −1 | 0  | 1  | Green |
| 6    | 1  | 1  | 1  | Red   |

Suppose we wish to use this data set to make a prediction for Y when
X1 = X2 = X3 =0 using K-nearest neighbors.
- (a) Compute the Euclidean distance between each observation and
the test point, X1 = X2 = X3 =0.
- (b) What is our prediction with K =1? Why?
- (c) What is our prediction with K =3? Why?
- (d) If the Bayes decision boundary in this problem is highly nonlinear, then would we expect the best value for K to be large or
small? Why?

#### Answer 7 :
- (a) Distance from (0, 0, 0) is sqrt of (X1² + X2² + X3²).

| Obs. | Calculation  | Distance  | Y     |
|------|--------------|-----------|-------|
| 1    | √(0 + 9 + 0) | 3.00      | Red   |
| 2    | √(4 + 0 + 0) | 2.00      | Red   |
| 3    | √(0 + 1 + 9) | √10 ≈ 3.16 | Red   |
| 4    | √(0 + 1 + 4) | √5 ≈ 2.24  | Green |
| 5    | √(1 + 0 + 1) | √2 ≈ 1.41  | Green |
| 6    | √(1 + 1 + 1) | √3 ≈ 1.73  | Red   |

(b) K = 1: **Green**. The single nearest neighbor is observation 5, which is Green.

(c) K = 3: **Red**. The three nearest neighbors are observations 5 (Green), 6 (Red) and 2 (Red), so Red wins 2 to 1.

(d) We would expect the best K to be **small**. A small K gives a more flexible boundary that can follow a highly non-linear shape. A large K averages over many points and smooths the boundary toward a straighter one.

#### THEORY : K-Nearest Neighbors (KNN)

KNN is a non-parametric method: it assumes no functional form for the relationship between the predictors and the response.

- To classify a test point:
1. Compute the distance from the test point to every training observation.
2. Pick the K closest observations.
3. Assign the class that appears most often among those K neighbors.

- Euclidean distance between points x and z with three predictors:
d = √((x1 − z1)² + (x2 − z2)² + (x3 − z3)²)

-- Choosing K:
- Small K: very flexible boundary, low bias, high variance, can overfit.
- Large K: smoother boundary, higher bias, lower variance, can underfit.

- The Bayes decision boundary is the ideal boundary that gives the lowest possible test error. KNN tries to approximate it. If it is highly non-linear, a smaller K usually works better.

## Applied

#### Question 8. This exercise relates to the College data set, which can be found in the file `College.csv` on the book website. It contains a number of variables for 777 different universities and colleges in the US. The variables are:

- `Private` : Public/private indicator
- `Apps` : Number of applications received
- `Accept` : Number of applicants accepted
- `Enroll` : Number of new students enrolled
- `Top10perc` : New students from top 10 % of high school class
- `Top25perc` : New students from top 25 % of high school class
- `F.Undergrad` : Number of full-time undergraduates
- `P.Undergrad` : Number of part-time undergraduates
- `Outstate` : Out-of-state tuition
- `Room.Board` : Room and board costs
- `Books` : Estimated book costs
- `Personal` : Estimated personal spending
- `PhD` : Percent of faculty with Ph.D.s
- `Terminal` : Percent of faculty with terminal degree
- `S.F.Ratio` : Student/faculty ratio
- `perc.alumni` : Percent of alumni who donate
- `Expend` : Instructional expenditure per student
- `Grad.Rate` : Graduation rate

Before reading the data into Python, it can be viewed in Excel or a text editor.

- (a) Use the `pd.read_csv()` function to read the data into Python. Call the loaded data `college`. Make sure that you have the directory set to the correct location for the data.
- (b) Look at the data used in the notebook by creating and running a new cell with just the code `college` in it. You should notice that the first column is just the name of each university in a column named something like `Unnamed: 0`. We don’t really want `pandas` to treat this as data. However, it may be handy to have these names for later. Try the following commands and similarly look at the resulting data frames:

  ```python
  college2 = pd.read_csv('College.csv', index_col=0)
  college3 = college.rename({'Unnamed: 0': 'College'},
                            axis=1)
  college3 = college3.set_index('College')
  ```

  This has used the first column in the file as an index for the data frame. This means that `pandas` has given each row a name corresponding to the appropriate university. Now you should see that the first data column is `Private`. Note that the names of the colleges appear on the left of the table. We also introduced a new Python object above: a *dictionary*, which is specified by `(key, value)` pairs. Keep your modified version of the data with the following:

  ```python
  college = college3
  ```

- (c) Use the `describe()` method of `college` to produce a numerical summary of the variables in the data set.
- (d) Use the `pd.plotting.scatter_matrix()` function to produce a scatterplot matrix of the first columns `[Top10perc, Apps, Enroll]`. Recall that you can reference a list `C` of columns of a data frame `A` using `A[C]`.
- (e) Use the `boxplot()` method of `college` to produce side-by-side boxplots of `Outstate` versus `Private`.
- (f) Create a new qualitative variable, called `Elite`, by binning the `Top10perc` variable into two groups based on whether or not the proportion of students coming from the top 10% of their high school classes exceeds 50%.

  ```python
  college['Elite'] = pd.cut(college['Top10perc'],
                            [0,0.5,1],
                            labels=['No', 'Yes'])
  ```

  Use the `value_counts()` method of `college['Elite']` to see how many elite universities there are. Finally, use the `boxplot()` method again to produce side-by-side boxplots of `Outstate` versus `Elite`.
- (g) Use the `plot.hist()` method of `college` to produce some histograms with differing numbers of bins for a few of the quantitative variables. The command `plt.subplots(2, 2)` may be useful: it will divide the plot window into four regions so that four plots can be made simultaneously. By changing the arguments you can divide the screen up in other combinations.
- (h) Continue exploring the data, and provide a brief summary of what you discover.

#### Answer 8: Saved in .ipynb files

#### Question 9. This exercise involves the Auto data set studied in the lab. Make sure that the missing values have been removed from the data.

- (a) Which of the predictors are quantitative, and which are qualitative?
- (b) What is the range of each quantitative predictor? You can answer this using the `min()` and `max()` methods in `numpy`.
- (c) What is the mean and standard deviation of each quantitative predictor?
- (d) Now remove the 10th through 85th observations. What is the range, mean, and standard deviation of each predictor in the subset of the data that remains?
- (e) Using the full data set, investigate the predictors graphically, using scatterplots or other tools of your choice. Create some plots highlighting the relationships among the predictors. Comment on your findings.
- (f) Suppose that we wish to predict gas mileage (`mpg`) on the basis of the other variables. Do your plots suggest that any of the other variables might be useful in predicting `mpg`? Justify your answer.

#### Question 10. This exercise involves the Boston housing data set.

- (a) To begin, load in the `Boston` data set, which is part of the `ISLP` library.
- (b) How many rows are in this data set? How many columns? What do the rows and columns represent?
- (c) Make some pairwise scatterplots of the predictors (columns) in this data set. Describe your findings.
- (d) Are any of the predictors associated with per capita crime rate? If so, explain the relationship.
- (e) Do any of the suburbs of Boston appear to have particularly high crime rates? Tax rates? Pupil-teacher ratios? Comment on the range of each predictor.
- (f) How many of the suburbs in this data set bound the Charles river?
- (g) What is the median pupil-teacher ratio among the towns in this data set?
- (h) Which suburb of Boston has lowest median value of owner-occupied homes? What are the values of the other predictors for that suburb, and how do those values compare to the overall ranges for those predictors? Comment on your findings.
- (i) In this data set, how many of the suburbs average more than seven rooms per dwelling? More than eight rooms per dwelling? Comment on the suburbs that average more than eight rooms per dwelling.
