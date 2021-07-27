## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/3)

## Decisions

To implement log<sub>b</sub>(x), where the base b could take any value, the simplest way is to implement the logarithm with only one base and then to use the logarithm base change rule (1). 

log<sub>b</sub>(x) = log<sub>c</sub>(x) / log<sub>c</sub>(b) (1)

It is an elegant solution which requires the implementation of two functions: the base change rule and the logarithm of one base b. The commonly used base is e since the derivative is simple. The approach we used is to start with an algorithm to find the nth root (base) given a power and a number and to invert the algorithm to find the power given the base (e) and a number.

Proceeding this way the precision can be adjusted, a better precision would result in less performance and vice versa. The complexity is of degree O(log(n)). For the use of a calculator the performance when not noticeable is in our view less important than the precision. The precision goes up to 15 digits after the coma.
