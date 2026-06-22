# Delta Lake MERGE Assignment

## Objective

Perform incremental data processing using Delta Lake and implement MERGE operations to update existing records and insert new records efficiently.

## Tools Used

* Databricks
* Apache Spark
* PySpark
* Delta Lake

## Dataset

The project uses two datasets:

1. **customer_master.csv** – Initial customer records.
2. **customer_incremental.csv** – New and updated customer records used for incremental processing.

## Steps Performed

### 1. Data Loading

* Loaded customer master dataset into a Spark DataFrame.
* Explored the dataset and verified the schema.

### 2. Data Cleaning

* Removed duplicate records.
* Handled missing values.

### 3. Delta Table Creation

* Converted the cleaned dataset into a Delta table.

### 4. Incremental Data Processing

* Loaded incremental customer data.
* Created a temporary view for processing.

### 5. MERGE Operation

* Updated existing customer records.
* Inserted new customer records.
* Performed UPSERT operations using Delta Lake MERGE.

### 6. Validation

* Verified row counts.
* Checked for duplicate customer IDs.
* Displayed the final merged dataset.

## Results

The Delta Lake MERGE operation successfully:

* Updated existing customer records.
* Inserted new customer records.
* Maintained data consistency.
* Prevented duplicate entries.

## Key Learnings

* Understanding Delta Lake architecture.
* MERGE and UPSERT operations.
* Incremental data processing.
* ACID transaction support in Delta Lake.
* Data validation techniques.

## Repository Structure

```text
Delta-Lake-Assignment
│
├── data
├── notebooks
├── screenshots
├── report
└── README.md
```

## Conclusion

This assignment demonstrated how Delta Lake MERGE can be used to efficiently process incremental data while maintaining reliable and consistent datasets.
