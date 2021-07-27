## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/2)

## Decisions

In order to implement ab<sup>x</sup>, there are two kinds of calculations here and a, b can take any value. First calculate b<sup>x</sup> which is the exponential calculation (c=b<sup>x</sup>). The base b raised to the power of x is equal to the multiplication of b, x times : b<sup>x</sup> = b*b..*b*b. (b is the base and x is the exponent).

### Negative exponents rule:
b-x = 1 / bx  
Then perform the multiplication calculation a*c (which is ab<sup>x</sup>). Means that there are b<sup>x</sup> as added： a+a+a….+a.
In this way, we can get 3 different and special bases (b) to do the calculation which is when b = π， b = e, and b =10. And for calculation of the π and e, we can be accurate to 15 decimal places. The complexity is O(nlog(n)).
