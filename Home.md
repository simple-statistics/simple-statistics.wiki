`simple-statistics` is a simple library for doing basic statistics. It's made to be broadly compatible, understandable, and reliable. It doesn't support everything - if you need something more check out the list of [[Other Statistics Libraries]]

# API

Basic contracts of functions:

* Functions do not modify their arguments e.g. change their order
* Invalid input, like empty lists to functions that need 1+ items to work, will cause functions to return `null`.

```javascript
ss.mean(x)
```

Mean of a single-dimensional Array of numbers.

```javascript
ss.sum(x)
```

Sum of a single-dimensional Array of numbers.

```javascript
ss.variance(x)`
```

[Variance](http://en.wikipedia.org/wiki/Variance) of a single-dimensional Array of numbers.

```javascript
ss.standard_deviation(x)`
```

[Standard Deviation](http://en.wikipedia.org/wiki/Standard_deviation) of a single-dimensional Array of numbers.

```javascript
ss.median(x)`
```

[Median](http://en.wikipedia.org/wiki/Median) of a single-dimensional array of numbers.

```javascript
ss.min(x)`
```

Finds the minimum of a single-dimensional array of numbers. This runs in linear `O(n)` time.

```javascript
ss.max(x)`
```

Finds the maximum of a single-dimensional array of numbers. This runs in linear `O(n)` time.


```javascript
ss.t_test(sample, x)`
```

Does a [student's t-test](http://en.wikipedia.org/wiki/Student's_t-test) of a dataset `sample`, represented by a single-dimensional array of numbers. `x` is the known value, and the result is a measure of [statistical significance](http://en.wikipedia.org/wiki/Statistical_significance).

```javascript
ss.r_squared(data, function)`
```

Find the [r-squared](http://en.wikipedia.org/wiki/Coefficient_of_determination) value of a particular dataset, expressed as a two-dimensional `Array` of numbers, against a `Function`.

```javascript
var r_squared = ss.r_squared([[1, 1]], function(x) { return x * 2; });
```

```javascript
ss.linear_regression()
```

Create a new linear regression solver.

```javascript
linear_regression.data([[1, 1], [2, 2]])
```

Set the data of a linear regression. The input is a two-dimensional array of numbers, which are treated as coordinates, like `[[x, y], [x1, y1]]`.

```javascript
linear_regression.line()
```

Get the linear regression line: this returns a function that you can give `x` values and it will return `y` values.

```javascript
var linear_regression_line = ss.linear_regression()
    .data([[0, 1], [2, 2], [3, 3]]).line();
linear_regression_line(5);
```