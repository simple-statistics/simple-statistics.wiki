`simple-statistics` is a simple library for doing basic statistics.

# API

* **`ss.mean(x)`**
* **`ss.sum(x)`**
* **`ss.variance(x)`**
* **`ss.standard_deviation(x)`**

Properties of a single-dimensional Array of numbers.

* **`ss.r_squared(data, function)`**

Find the [r-squared](http://en.wikipedia.org/wiki/Coefficient_of_determination) value of a particular dataset, expressed as a two-dimensional `Array` of numbers, against a `Function`.

```javascript
var r_squared = ss.r_squared([[1, 1]], function(x) { return x * 2; });
```