## [Implementation](https://github.com/weibolu-rm/ETERNITY/issues/6)
## Decisions

The Sinh is the hyperbolic analogue to the standard trigonometric sine function.While sine is defined through its use of the unit circle, sinh makes use of hyperbola. This makes them both very similar functions but fundamentally different. Hyperbolic functions are generally used when computing angles and distances for hyperbolic geometry, as well as in various physics calculations. The definition of the hyperbolic sine function makes use of the natural exponential function as well as Euler’s constant. Our implementation of sinh uses the exponential function that we had previously implemented. There are three equivalent ways to compute the hyperbolic sine:

![Different Hyperbolic Sine Computations](https://wikimedia.org/api/rest_v1/media/math/render/svg/d76061187311ba05b8b8f0f2dd92423af8428acb)

We decided to use the first definition simply because division 2 is much easier to compute than division by an exponential variable.