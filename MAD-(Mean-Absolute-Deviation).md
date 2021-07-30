## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/4)

## Decisions

Computing the MAD is a straightforward process, because there is no need to make numerical approximations (unless the input values are themselves irrational). Therefore, the function implementation is inspired by the algorithm a human would use to calculate MAD by hand.

That is, first the mean is found by summing all input values (using reduction in the implementation) and dividing by the number of input values. Then, the absolute difference from the mean and each input is found and summed together. Finally, the sum is divided by the number of inputs and the result returned.

The biggest advantage of this approach is that it is easy to read and understand the logical steps in the implementation, making this more maintainable and easy-to-fix. It also has the advantage of using separations of concerns as each logical part of the function is computed separately. There are no noticeable disadvantages to this implementation, as it achieves a complexity of O(n), where n is the number of input values.
