## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/5)

## Decisions
The implementation of standard deviation was inspired by its simple step-by-step operation that is easily hand calculated. Since standard deviation measures how spread-out numbers are, its input is a data set.
 
### First approach:

1. Find the mean of the data set
2. For each data point, find the square of its distance to the mean
3. Sum the values from Step 2
4. Divide by the number of data points
5. Take the square root
 
### Second approach:

1. Find the sum of the dataset
2. Find the sum of the square of the dataset
3. Square of the value from Step 1
4. Divide by the number of data points
5. Subtract the values from Step 2 and Step 4
6. Divide by the number of datapoints
7. Take the square root
 
Since standard deviation must measure the distance of each point, its complexity is O(n). The first approach is very straightforward yet inconvenient when there is a large dataset. The second approach is more advantageous as we avoid calculating the mean, the difference from the mean, and the square of the difference from the mean. Therefore, the latter was implemented to calculate the standard deviation of a dataset.

Reference: https://www.youtube.com/watch?v=0iA8okfx-E8&t=199s
