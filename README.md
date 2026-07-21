# DAA-EX-1
# Implementation and Performance Analysis of Interpolation Search

## Overview

This project implements and analyzes the performance of the Interpolation Search algorithm on uniformly distributed sorted datasets. The performance is compared with the Binary Search algorithm across different dataset sizes to evaluate their efficiency in terms of execution time and search operations.

Interpolation Search performs exceptionally well on uniformly distributed data by estimating the probable position of the target element, whereas Binary Search divides the search space equally at every step. This project demonstrates the strengths and limitations of both algorithms through practical experimentation.

## Problem Statement

Given a sorted array of uniformly distributed integers, implement Interpolation Search to find the position of a target element. Compare its performance with Binary Search for the following dataset sizes:

* 1,000 elements
* 5,000 elements
* 10,000 elements
* 50,000 elements
* 100,000 elements

The comparison focuses on:

* Execution time
* Number of comparisons (optional)
* Search efficiency for uniformly distributed data

## Objectives

* Implement Interpolation Search.
* Implement Binary Search.
* Generate uniformly distributed sorted datasets.
* Analyze and compare the performance of both algorithms.
* Visualize the execution time differences for various input sizes.

## Algorithms Used

### Interpolation Search

Interpolation Search predicts the likely position of the target element using the formula:

> pos = low + ((target - arr[low]) × (high - low)) / (arr[high] - arr[low])

#### Time Complexity

| Case         | Complexity   |
| ------------ | ------------ |
| Best Case    | O(1)         |
| Average Case | O(log log n) |
| Worst Case   | O(n)         |

### Binary Search

Binary Search repeatedly divides the search space into two equal halves.

#### Time Complexity

| Case         | Complexity |
| ------------ | ---------- |
| Best Case    | O(1)       |
| Average Case | O(log n)   |
| Worst Case   | O(log n)   |

## Project Structure

```
Implementation-and-Performance-Analysis/

│── interpolation_search.py
│── binary_search.py
│── performance_analysis.py
│── datasets/
│── graphs/
│── README.md
```

## Dataset Sizes

The algorithms are tested using uniformly distributed sorted arrays of:

```
1000
5000
10000
50000
100000
```

## Performance Parameters

The following parameters are analyzed:

* Search execution time
* Number of iterations (optional)
* Position of the target element
* Algorithm efficiency for large datasets

## Sample Output

```
Dataset Size : 10000

Target Element : 6789

Interpolation Search:
Position Found : 6789
Execution Time : 0.000008 seconds

Binary Search:
Position Found : 6789
Execution Time : 0.000014 seconds
```

## Performance Analysis

| Dataset Size | Interpolation Search | Binary Search |
| ------------ | -------------------- | ------------- |
| 1,000        | Faster               | Fast          |
| 5,000        | Faster               | Fast          |
| 10,000       | Faster               | Fast          |
| 50,000       | Faster               | Fast          |
| 100,000      | Faster               | Fast          |

> **Note:** Interpolation Search performs better when data is uniformly distributed. For non-uniform datasets, Binary Search generally provides more consistent performance.

## Advantages of Interpolation Search

* Faster for uniformly distributed datasets.
* Average complexity of O(log log n).
* Efficient for large sorted arrays.

## Limitations

* Requires sorted data.
* Performance decreases for non-uniform distributions.
* Worst-case complexity can become O(n).

## Applications

* Database indexing.
* Large sorted datasets.
* Search engines and information retrieval systems.
* Numerical and scientific computations.

## Future Enhancements

* Compare performance with Linear Search.
* Include graphical visualization using Matplotlib.
* Analyze performance on non-uniform datasets.
* Perform memory usage analysis.

## Conclusion

This project demonstrates that Interpolation Search can significantly outperform Binary Search for uniformly distributed sorted datasets. However, Binary Search remains more reliable for general-purpose searching because of its guaranteed logarithmic performance. The comparative analysis highlights the importance of selecting search algorithms based on the characteristics of the input data.

---

### Technologies Used

* Python 3
* Time Module
* Matplotlib (for visualization)
* NumPy (optional for dataset generation)

### Author

**Akash N**
B.E. Computer Science and Engineering (AI)
Chennai Institute of Technology, Chennai
