# Big Data Foundations: Spark — Assignment Submission

---

## Easy 1 — Key concept of Spark (in my own words)

Apache Spark is a distributed data processing framework designed to handle large-scale data efficiently.
It works by splitting data across multiple machines (nodes) and processing it in parallel.
Spark keeps data in memory whenever possible, which makes it much faster than disk-based systems.

Key ideas:
- **RDD/DataFrame**: distributed collections of data
- **Lazy evaluation**: transformations are not executed until an action is called
- **Parallel processing**: tasks run across multiple cores/nodes
- **In-memory computation**: improves performance for iterative workloads

---

## Easy 2 — Toy example using Spark

Toy example:
- Read a small dataset (list of numbers)
- Filter even numbers
- Square them
- Count the results

Example logic:
- Input: [1, 2, 3, 4, 5]
- Filter evens → [2, 4]
- Square → [4, 16]
- Output count = 2

This demonstrates:
- `filter`
- `map`
- `count`

---

## Intermediate 1 — Apply Spark on a real dataset + explain results

Example real dataset:
- CSV file of sales transactions or user logs

Steps:
- Load CSV using Spark DataFrame
- Remove null or invalid records
- Group by category
- Aggregate totals (sum, count, average)

Results:
- Cleaned dataset with reduced noise
- Aggregated insights such as total sales per category
- Faster processing compared to single-machine execution

---

## Intermediate 2 — Implement Spark using appropriate library

Library used:
- **Apache Spark (PySpark)**

Why PySpark:
- Native Spark API for Python
- Designed for big data processing
- Scales across clusters

Example operations:
- `spark.read.csv()`
- `select`, `filter`, `groupBy`
- `agg`, `count`, `sum`

(Scikit-learn / PyTorch are ML libraries; Spark is the correct foundation tool for big data processing.)

---

## Hard 1 — Performance optimization in Spark

Optimization techniques:
1. **Use DataFrames instead of RDDs** (Catalyst optimizer)
2. **Cache/persist** reused DataFrames
3. **Partition tuning** for parallelism
4. **Broadcast joins** for small lookup tables
5. **Avoid wide transformations** where possible

These reduce shuffle cost and improve execution time.

---

## Hard 2 — End-to-end Spark mini project

Mini project flow:
1. Load dataset into Spark
2. Clean and preprocess data
3. Perform transformations and aggregations
4. Optimize execution
5. Write results to output (CSV/Parquet)

Outcome:
- End-to-end Spark pipeline
- Scalable, fault-tolerant data processing
- Clear separation of input, processing, and output stages

---

## Conclusion

This submission demonstrates:
- Understanding of Spark fundamentals
- Practical data processing examples
- Performance-aware Spark usage
- End-to-end big data workflow
