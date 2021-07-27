## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/1)

## Decisions

We have a basic understanding of how trigonometric functions such as sin, cos and tan work when picturing the trigonometric identity circle. On computers however, these functions are approximations that make use of derivatives or series such as the Taylor series (Abramowitz M., Stegun I.A. (eds.) - Handbook of mathematical functions p.81) Additionally, these approximations need to be fast. Trigonometry can be used in many applications, namely for calculating angles in video games or simulations. 

Arccos is simply the inverse function of the cos function. To be one-to-one, the range is limited to [0,pi].
The implementation we chose was adapted by Nvidia, a computer graphics company which makes heavy use of fast and precise trigonometric calculations. The approximation uses polynomial approximations which is easy to implement through code (approximations by C. Hastings, Jr., Approximations for digital computers. Princeton Univ. Press, Princeton, N.J., 1955). https://developer.download.nvidia.com/cg/acos.html 

The absolute error range is less than 6.7e-5 which is well enough for our application. The simple calculations make this implementation well within O(1) time complexity. The advantage of this implementation is that it is fast and precise. The disadvantage is that it makes use of “magic numbers”. However, those have been proven to be reliable over the decades that they were used.
