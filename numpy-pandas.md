# pandas

* series - one column's data -- always of one dtype
    * built on numpy array
* dataframe - one 2-D data
    * several series sharing common row index



```python

import pandas as pd

orders = pd.DataFrame({"col1": [], "col2": []})
##or
orders = pd.DataFrame([{"col1": one_val, "col2": oneval}, {..}, {..}])


## read from file
df = pd.read_excel("filename.xlsx")
df = pd.read_csv("filename.csv")


## loc slices are inclusive of begin and end
## masks work on loc.
df.loc["row_label", "col_label"]

## iloc slices behave like regular py slices
df.iloc[row_position, col_position]

## set this column as the per-row index
new_dataframe = a.set_index("col_name")

## get one column
df['one_col']        ## result is a series
df[['col1','col2']]  ## result is another df, mutli columsn as passes as [ [list] ]

## also using loc
df.loc[:, 'one_col']
df.loc[:, ['col1', 'col2']]

## you can quickly say one new column is soem operations on existin colmns
sales['profit'] = sales['revenue'] - sales['cost']

## map a column values to another value and store as a new column
education_order = {"High School": 0, "Graduate": 1, "Postgraduate": 2}
df["education_code"] = df["education"].map(education_order)

## get a tick-box mapping
new_df = pd.get_dummies(applicants["city"], dtype=int)

```

## useful functions

```python
dataframe.shape    ## is a property -- is a tuple
dataframe.ndim     ## is a property -- number of dimensions
dataframe.dtypes   ## is a property - gives the type of each column. (is a series)
dataframe.head(n)  ## default = 5
dataframe.tail(n)  ## default = 5
dataframe.info()   ## prints general detail on all columns, returns None!
dataframe.describe() ## give details only on numeric column, return the information - mean/std/min/25%/50%/75%/max

len(dataframe)     ## gives num rows

## sorting -- the index travels with the sorted rows.. so .loc[old_index] will give the same row, but iloc[n] can be diff!!
dataframe.sort_values(by=["col1","col2"], ascending=[False, False])

## get nulls -- give another df that is of the same size
df.isnull()
df.isna()  ## exact alias of isnull()
df.notnull()
df.notna()  ## exact alias of notnull()

## get counts of nulls - one entry per column.
df.isnull().sum()
## get counts of all nulls in the df -- returns a int
df.isnull().sum().sum()
## cond on one column - sum() gives a int
(df['col'] == False).sum()
## get a bool per column
raw_students.isnull().any()

## drop null values , by default drops rows. axis=1, drops columns
df.dropna()
df.dropna(axis=1)

## fill with a said value
value = df[column_name].mean()
newdf = df[column_name].fillna(value)

## duplicated -- gives True if a row is a dup of another row. First row is False, the further ones are True
df.duplicated()
## check only select columns
df.duplicated(subset=["colname1","colname2"])
## remove duplicates
newdf = df.drop_duplicates()

## get unique values
df[colname].unique()

## .str.next_func() -- apply next_stringy_func() on every item on the given column
df[new_col] = df[col].str.strip().str.title()

## convert -- note -- astype dirclty works on the column (not over .str)
df[new_col] = df[col].astype(int)
## overwrites same col
df[col] = df[col].astype(int)

list_var = df[col].tolist()

## grouping

### .groupby("col") shrinks the df into as many rows as there are distinct values in "col"
df.groupby(["col1", "col2"])["value_col_name"].agg_fn()

## result is a df -- note the double [[..]]
df.groupby(["col1", "col2"])[["value_col1_name", "value_col2_name"]].agg_fn()

## rows that have NaN values on the "grouping" column are DROPed !!
## groupby(..., dropna=False)
## groupby(..., as_index=False) ## .. see below

## eg  agg_fn() - min(), max(), sum(), mean(), count()
df.groupby("city")["amount"].sum()            ## equivlent SQL: SELECT city, SUM(amount) FROM orders GROUP BY city;
df.groupby("city")["amount"].agg(["sum", "mean", "max", "min", "count"])
## name your columns
df.groupby("city").agg(
    total_amount=("amount", "sum"),
    total_qty=("quantity", "sum"),
    avg_amount=("amount", "mean"),
)

g  = df.groupby(["col1", "col2"])     # DataFrameGroupBy object
sg = g["value_col_name"]              # SeriesGroupBy  (single column via [] with a string)
r  = sg.sum()                         # Series, indexed by a MultiIndex of (col1, col2)

## What groupby does to the index:
##     When you aggregate, the group keys become the index of the result.
##     With two keys, each row label is a tuple of (col1, col2). That’s a MultiIndex, which is a hierarchical index with multiple levels

r.reset_index()  ## converts the Index()/MultiIndex() into column(s) again

## get a new df directly w/o bothering with intermediate groupby objects
newdf = df.groupby(["col1", "col2"], as_index=False)["value"].sum()

## merging

## same as SQL -- JOIN

left_df.merge(right_df, on="shared_col_name", how="inner")      ## how = one of inner/left/right/outer/cross  (cross is similar to outer without any on)
## when the 2 dfs has diff col-names -- the result gets both the cols
left_df.merge(right_df, left_on="col_name_on_left", right_on="col_name_on_right", how="inner")

## we always merge first -- get the new df , and the group-by after it.. Same as SQL order.

## if the col exist with same name on both sides, but isn't called out on the on=[..], then the appear as col_x/col_y .. control this with suffixes=("_left","_right")


## correlation matrix
corr_matrix = df[["col1", "col2"]].corr()

```

* on series

```python
##
series = pd.Series([..int-list..])

series.mean()
series.median()
series.mode().tolist()  ## when there are multiple values
series.min()
series.max()
series.value_counts()
series.value_counts(normalize=True) .. gives relative scale on each value on 0 to 1.

```


# numpy

* np.ndarray is the basic datatype - an array of a fixed shape and type
    * has a `a.shape` - gives a tuple. Each entry size of that dimensions. Lenght of tuple indicates how many dimensions there are
    * has a `a.dtype` - give the dataypte of each member. All members across all dimentions are the same. This is why numpy ararys are faster.
    * note that the above are properties (not methods)
* your create with the np.array() function (note the type name is ndarray)

* arithmetic operators give new arrays
* masks - give booleans of the same size for the given expression
    * array[mask] .. gives a new array (not a view)


```python
## basic array

# from a list
a = np.array([1,2,3])

## also
zeroes = np.zeroes(shape)
one = np.ones(shape)
full = np.full(shape, same_value)  ## fills the same_value to the full shape
full = np.array([same_value]*n_dim)  ## fills the same_value to the full shape
empty = np.empty(shape)            ## uninitialized array

# from a range, std py behavior - includes start, exclude stop, has an step=1 (as default)
a = np.arange(1,13).reshape(3,4)

# linspace - includes start and stop
a = np.linspace(start,stop,num_points)

new_array = np.sort(in_array)

## give the indices that would pick the array in sorted fashion
indices_array = np.argsort(in_array)

```

## indexing

```python

a[1, 2]        # single element -> 7                   .. collapses 2d to scaler
a[0]           # first row -> [1 2 3 4]                .. collapses 2d to 1D
a[:, 1]        # second column -> [ 2  6 10]           .. collapses a 2D to 1D
a[0:2, 1:3]    # rows 0-1, cols 1-2 -> [[2 3], [6 7]]  .. result is 2D
a[:, -1]       # last column -> [ 4  8 12]
a[::2, ::2]    # every other row & col -> [[ 1  3], [ 9 11]]
a[::-1]        # rows reversed
a[:, ::-1]     # columns reversed

```

* views vs copies
    * basic slices give a view

```python
b = a[0:2, 0:2]
b[0, 0] = 99   # a[0, 0] is now 99 too
c = a[0:2, 0:2].copy()  # independent copy

np.shares_memory(a, v)   # True
v.base is a              # True for a direct view

```

* arithmetic operatos give a new copy

* sum on axis
    * A good way to remember it is through the shape: the axis you pass disappears.

```python
a = np.array([[1, 2, 3],
              [4, 5, 6]])     # shape (2, 3)

a.sum(axis=0)   # [5 7 9]    -> 1+4, 2+5, 3+6   shape (3,)
a.sum(axis=1)   # [ 6 15]    -> 1+2+3, 4+5+6    shape (2,)
a.sum()         # 21         -> everything

b = np.cumsum(a) ## do a cumulative sum .. a flattened same num-elems result

```

## some basic ops

```python

a.reshape(1,2)   ## total elems before and after should match
a.flatten()      ## gives a 1D array
a.T              ## transpose of .. notice its a member. its a view

## aritmentic work directly

scaled = a * 2
added  = a + 2

## vetor additions / matric additions work as is as long as size is same
new = a + b

## dot product if both are 1D/1D -- works with a new __matmul__ dunder method
dot_product = a @ b
## if one if 1D , the its automatcially promoted as row-vector/column-vvector, and regular matrix mult
oneD_result = twoDarray @ oneDarray  ## oneDarray promoted to (n,1) column array
oneD_result = oneDarray @ twoDarray  ## oneDarray promoted to (1,n) row array
## regu matric mul .. raises ValueError if dims dont match
matrix_mul = a @ b

## diff between every elem . result is of size n-1
## always works on the last dim - a (4,3) becomes (4,2).
## axes=0 works on column. 
## n=2 works on 2 elems.. (4,4) becomes (4,2)
diff = a.diff()

```

### summng with axis

```python

a.sum(axis=2)

```

### looping

```python

for ind, value in series.items():
   print (f'index: {ind}, value: {val}')

## effectively another series
for ind, value in df['one_col'].items():
   print (f'index: {ind}, value: {val}')

for row in df['one_col'].itertuples():
   print (f'index: {row.Index}, col1: {row.col1_name} col2: {row.col2_name}')

```



## broadcasting rules

Broadcasting allowing arrays of different shapes to combine in operations when dimensions are compatible.

Compatibility Rules: When combining arrays, compare shapes from right to left:
* Dimensions must be equal, OR
* One of the dimensions must be 1, OR
* Missing dimensions are treated as 1

```python

[[1,2,3],[4,5,6]] + 5 ## (2,3) + scaler = ok
[[1,2,3],[4,5,6]] + [10,20,30] ## (2,3) + (3,) = ok .. right to left 3=3, 2=missing okay
[[1,2,3],[4,5,6]] + [[10,20,30],[40,50,60]] ## (2,3) + (2,3) = ok .. right to left 3=3, 2=2 okay
[[1,2,3],[4,5,6]] + [[1],[2]] ## (2,3) + (2,1) = ok .. right to left 3=1(matches one), 2=2 okay

[[1,2,3],[4,5,6]] + [10,20] ## (2,3) + (2,) = NOT OKAY.. right to left 3!=2

```

## random

```python

## setting the same seed gets teh same random numbers
np.random.seed(42)

## get a random number in a range, n times -- give a np.array
##  eg: result of a dice-roll 100 times
rolls = np.random.randint(1, 7, 100)
## get a (nxm) array
rolls = np.random.randint(1, 7, (10000,10))

## gera a randon number in range (0 to 1) for the given size
rand_matrix = np.random.random((2,3))

```

# scipy

```python
import numpy as np
from scipy.stats import norm

norm.pdf(1)                         # pdf-value at 1 - 

norm.cdf(1)                         # standard normal, P(X <= 1) = 0.8413
                                    # loc is your mean, scale is your standard-deviation
norm.cdf(178, loc=170, scale=8)     # heights: P(height <= 178) = 0.8413 (same, since 178 is 1σ above 170)

p_myintrest_range = norm.cdf(high_val) - norm.cdf(low_value)

my_bell = norm(loc=170, scale=8)
prob_le_170 = my_bell.cdf(170)


from scipy import stats


## t-statistic = signal/noise   .. where signal = mean-popmean, noise=std_dev/(sqr_root(n))
## alternative = "greater"/"lesser"
result = stats.ttest_1samp(series, popmean=38, alternative="two-sided")
## result is a named-tuple
print(result.statistic, reslt.pvalue)



```


# matplotlib

* figure - entire canvas
* axis   - on chart on that figure


```python
import matplotlib.pyplot as plt


## create a new figure with one axis
fig = plt.figure(figsize=(x_in, y_in))
## if you pass x,y >= 2, then axes is 2D, if one of them >=1, then 1D, otehrwise scaler
fig, axes = plt.subplots(2, 3, figsize=(x_in, y_in))

## set the data for x-axis and y-axis for that axis as a line-graph
ax.plot(sales["month"], sales["revenue"])
ax.set_xlabel("Month")
ax.set_ylabel("Revenue")
ax.set_title("Month on Month Revenue")

# 2 lines on same axis
ax.plot(sales["month"], sales["revenue"], label="...", marker="o", color="tab:brown", linestyle="--")
ax.plot(sales["month"], sales["costs"], label="...", marker="x", color="tab:green")
ax.legend()

## render the figure
plt.show()

## save to a file
plt.savefig("revenue_chart.png", dpi=300)

```

** supported tableu colors:

```
tab:blue    #1f77b4
tab:orange  #ff7f0e
tab:green   #2ca02c
tab:red     #d62728
tab:purple  #9467bd
tab:brown   #8c564b
tab:pink    #e377c2
tab:gray    #7f7f7f  grey is an alias
tab:olive   #bcbd22
tab:cyan    #17becf

```


* multiple

```
## create a new figure with one axis
fig, axes = plt.subplots(2,3)
axes[0,2].plot(x_values, y_values)
```

* diff types

```python
ax.plot(x_values, y_values)
ax.bar(x_values, y_values)
ax.scatter(x_values, y_values)
ax.scatter(x_values, y_values, c=color_values)   ## color_values is a list of same size, with a value from 0 to N for each point.

```

* seaborn

```python

import matplotlib.pyplot as plt
import seaborn as sns

# it will start from first and take so many bins
# each bin includes lower-value/excludes higher value, except last-bin, which includes that value!!
sns.histplot(data=df, x="column", bins=[50, 60, 70, 80, 90, 100])
# split the range into n bins
sns.histplot(data=df, x="column", bins=10)


sns.boxplot(data=raw_students, x="city", y="math_score")

sns.heatmap(corr_matrix, annot=True, cmap="blue")

plt.show()

```

# sklearn

```python
from sklearn.preprocessing import LabelEncoder

encoder = LabelEncoder()
## simply maps all values alphabetaically from 0, 1, 2..
## and returna list of the values
print(encoder.fit_transform(applicants["education"]))

from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
scaled = scaler.fit_transform(X[['col1','col2']], colums=['result_colname1', 'result_colname2'])
scaler.fit(X_train)
scaled = scaler.transform(X_train)

scaled.mean_
scaled.scale_  ## give the std-devian/spread (the 1 value) for each feature


from sklearn.preprocessing import MinMaxScaler
mm = MinMaxScaler()


from sklearn.model_selection import train_test_split
## output keeps the input type.
X_train, X_test = train_test_split(X, test_size=0.25, random_state=2)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

from sklearn.neighbors import KNeighborsClassifier
knn.fit(X_train, y_train) # training a ML model (supervised learning)
y_pred = knn.predict(X_test)

from sklearn.metrics import accuracy_score
## for classification problresm ( fraction of correction-prediction )
accuracy_score(y_test, y_pred)

from sklearn.metrics import r2_score
##  r2_score  = 1 - (mse_pred/mse_mean_baseline) .. in the range [0,1]
score = r2_score(y_test, y_pred)

from sklearn.metrics import confusion_matrix
from sklearn.metrics import precision_score, recall_score, f1_score
## both inputs are 1-D array.
cm = confusion_matrix(actual, predicted)
score = recall_score(actual, predicted)

from sklearn.metrics import ConfusionMatrixDisplay
ConfusionMatrixDisplay(cm).plot(cmap='Blues');

from sklearn.metrics import mean_absolute_error, root_mean_squared_error

from sklearn.linear_model import LinearRegression, Ridge, Lasso
model = LinearRegression()
## or model = Ridge(alpha=2)
## or model = Lasso(alpha=2)
model.fit(x_train_scaled, y_train)
model.coef_          ## list for each feature
model.intercept_     ## one value

y_pred = model.predict(x_test_scaled)

from sklearn.linear_model import LogisticRegression
model.predict_proba(x_test)

## study co-effecients against features
pd.DataFrame({"coeff": model.coef_}, index=X_train.columns).round(2)


from sklearn.tree import DecisionTreeClassifier, export_text, plot_tree
tree = DecisionTreeClassifier()  ## hyper-parameters: max_depth=3, max_leaf_nodes=10, random_state=42
                                 ##                   min_samples_leaf
tree.fit(X_train , y_train)

y_pred = tree.predict(X_test)
y_proba = tree.predict_proba(X_test)

## does both predict and accuracy_score
tree.score(X_val, Y_Val)

tree.get_depth()
tree.get_n_leaves()

## gives a normalized scle of features
importances = tree.feature_importances_

plt.figure(figsize=(14, 6))
plot_tree(tree, feature_names=features, filled=True)
plt.show()

## bar plot features
feat_importances = pd.Series(importances, index=features)
feat_importances = feat_importances.sort_values(ascending=False)
sns.barplot(x=feat_importances.index, y=feat_importances.values, hue=feat_importances.index, palette="viridis", legend=False)

from sklearn.ensemble import BaggingClassifier, AdaBoostClassifier
from sklearn.ensemble import GradientBoostingClassifier, RandomForestClassifier

gbc = GradientBoostingClassifier(n_estimators=100, max_depth = 3, learning_rate=0.1)
gbc.fit(X_train, y_train)

from xgboost import XGBRegressor
from lightgbm import LGBMRegressor

model_try = XGBRegressor(n_estimators=500, early_stopping_rounds=10, random_state=42,
                         max_depth=3, subsample=0.8, reg_lambda=2)

from sklearn.neighbors import KNeighborsClassifier # kNN
from sklearn.svm import SVC

## to study neighbours of knn
idx = knn.kneighbors(df_with_test_x, return_distance=False)[0]
df.loc[X_train.index[idx]]


svm = SVC(kernel='linear', C = 1)  ## other hyper param
                                   ##  class_weight={0: 0.56, 1: 5.0})   or class_weight="balanced"
                                   ##    balanced -> class_weight = (total_samples / (n_classes × samples_in_class))
                                   ##        (not a number from 0->1, but siply relatiave number to each class)
svm.support_  ## give the support vectors


from sklearn.cluster import KMeans, AgglomerativeClustering, DBSCAN # clustering algorithms.
from sklearn.metrics import silhouette_score

kmeans = KMeans(n_clusters=4, random_state = 42)
kmeans.fit(X_scaled)
df['kmeans'] = kmeans.labels_

score = silhouette_score(X_scaled, df['kmeans'])

agg = AgglomerativeClustering(n_clusters=4)
agg.fit(X_scaled)

dbscan = DBSCAN(eps = 0.5 , min_samples=5)
dbscan.fit(X_scaled)
df['dbscan'] = dbscan.labels_

```

## pipeline

```python
## roughly does this
class Pipeline:
    def fit(self, X, y):
        Xt = X
        for name, step in self.steps[:-1]:        # all but last
            Xt = step.fit_transform(Xt, y)        # learn + transform
        self.steps[-1][1].fit(Xt, y)              # last: just fit
        return self

    def predict(self, X):
        Xt = X
        for name, step in self.steps[:-1]:
            Xt = step.transform(Xt)               # transform only, no refit
        return self.steps[-1][1].predict(Xt)      # last: predict

```

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('svm', SVC(kernel='linear'))
])

pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

## folds

```python
from sklearn.model_selection import cross_val_score, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(pipeline, X_train, y_train, cv=cv, scoring='f1')
average_score = scores.mean()
```

grid-search

```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'svm__C': [0.01, 0.1, 1, 10],
    'svm__kernel': ['linear', 'rbf', 'poly']
}

grid_search = GridSearchCV(pipeline, param_grid, cv=cv, scoring='f1')
grid_search.fit(X_train, y_train)

print(grid_search.best_score_)
print(grid_search.best_params_)
```
