# Strategy Notes — Missing Value Comparison

## Strategies Under Evaluation

### 1. Drop Rows / Columns
- **When to use:** High missing rate (>50%), MCAR assumption holds.
- **Risk:** Data loss, bias if not MCAR.

### 2. Mean / Median / Mode Imputation
- **When to use:** Low missing rate, numeric or categorical features.
- **Risk:** Reduces variance, ignores feature relationships.

### 3. Forward / Backward Fill
- **When to use:** Time-series or ordered data.
- **Risk:** Not applicable to shuffled tabular data.

### 4. KNN Imputation
- **When to use:** Moderate missing rate, features are correlated.
- **Risk:** Computationally expensive on large datasets.

### 5. Iterative Imputation (MICE)
- **When to use:** Complex relationships between features.
- **Risk:** Slower, requires careful hyperparameter tuning.

## Notes
_Add experiment-specific observations here as you run the notebooks._
