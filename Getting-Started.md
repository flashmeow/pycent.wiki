## Installation
Installation is easy!

`pip install pycent`

will get you the latest version of pycent.

## Basic usage

### Getting the value of a percent

5% of 20 is what? --> 1

```
>>> import pycent
>>> pycent.percent_of(5, 20)
1.0
```

### Getting the percent of a value

10 is what percent of 25? --> 40%
```
>>> import pycent
>>> pycent.percentage(10, 25)
40.0
```

## Advanced usage
### Specifying number of decimals for percent of a value
```percentage``` can take an optional third value: the number of decimal places to round to.