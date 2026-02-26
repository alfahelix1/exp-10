## STUDY OF PANDAS LIBRARY

---

## 1. Aim

To study and implement basic operations of the Pandas library including Series, DataFrame creation, manipulation, and statistical analysis.

---

## 2. Functions Used

- `pd.Series()`
- `pd.DataFrame()`
- `shape`
- `size`
- `columns`
- `dtypes`
- `loc[]`
- `iloc[]`
- `head()`
- `tail()`
- `drop()`
- `mean()`
- Conditional filtering

---

## 3. Theory

Pandas is a powerful Python library used for data manipulation and analysis. It provides:

- Series (1D labeled array)
- DataFrame (2D labeled tabular structure)
- Data cleaning and transformation tools
- Statistical and analytical functions

It is widely used in data science, machine learning, and exploratory data analysis.

---

## 4. Algorithms (Problem Wise)

### Problem 1: Create a Series

Algorithm:
1. Import Pandas library.
2. Create a Series using `pd.Series()`.
3. Print the Series.

---

### Problem 2: Create a DataFrame

Algorithm:
1. Create a dictionary with keys as column names.
2. Pass dictionary into `pd.DataFrame()`.
3. Print DataFrame.

---

### Problem 3: Find Structure of DataFrame

Algorithm:
1. Use `shape` to get rows and columns.
2. Use `size` to get total elements.

---

### Problem 4: Display Column Names

Algorithm:
1. Use `columns` attribute.
2. Print column names.

---

### Problem 5: Check Data Types

Algorithm:
1. Use `dtypes`.
2. Display data type of each column.

---

### Problem 6: Access Individual Column

Algorithm:
1. Use `df["ColumnName"]`.
2. Display selected column.

---

### Problem 7: Access Specific Row

Algorithm:
1. Use `df.loc[index]`.
2. Display row.

---

### Problem 8: Access Specific Element

Algorithm:
1. Use `df.iloc[row_index, column_index]`.
2. Display value.

---

### Problem 9: Display Head and Tail

Algorithm:
1. Use `df.head()` to display first 5 rows.
2. Use `df.tail()` to display last 5 rows.

---

### Problem 10: Add New Column

Algorithm:
1. Create a new column using assignment.
2. Insert grade values.
3. Display updated DataFrame.

---

### Problem 11: Update Data in DataFrame

Algorithm:
1. Use `df.loc[row_index, column_name]`.
2. Assign new value.
3. Display updated DataFrame.

---

### Problem 12: Delete a Column

Algorithm:
1. Use `df.drop(column_name, axis=1, inplace=True)`.
2. Display updated DataFrame.

---

### Problem 13: Perform Statistical Analysis

Algorithm:
1. Select numeric column.
2. Use `.mean()` to calculate average.
3. Display result.

---

### Problem 14: Apply Filtering Condition

Algorithm:
1. Use conditional statement inside DataFrame.
2. Filter rows where marks > 80.
3. Display filtered DataFrame.

---

## 5. Conclusion

Pandas provides powerful and flexible data structures for handling structured data efficiently. It simplifies data manipulation, filtering, statistical analysis, and data transformation, making it an essential tool for data analysis and machine learning tasks.

---
