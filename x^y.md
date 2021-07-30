## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/7)

## Decisions

The implementation of x<sup>y</sup> using only integers is fairly easy. One can simply write a recursive function to multiply x, y number of times, while decrementing the value of y after every loop iteration. The complexity of implementing this function comes when making sure it also accurately works when passing in decimal or floating point values. Similarly to the other complex functions implemented in our ETERNITY calculator, we chose to implement the power function by using a Taylor Series approximation, which allows us to approximate the value of x power y with a decent amount of accuracy.

The first step of our implementation is checking if x is equal to 0. If so, we can immediately stop the execution of the method and return 0 as a result, since 0 to the power of anything is equal to 0. The next step of our implementation was to develop a method to calculate the Taylor Series approximation of x power y, which would work for either passed in integer values or even passed in decimal values.

Reference: [Implementing the Exponential Function — pseudorandom.com](https://www.pseudorandom.com/implementing-exp)