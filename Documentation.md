```python
from timeseries import TimeSeries
```

The `TimeSeries` class is used to store a series of points `(timestamp, value)` with a fixed interval between timestamps. Timestamps are expected to be in **milliseconds**.

The `TimeSeries` class can be instantiated using a dictionary

```python
series = TimeSeries({ 1351728000000: 1000, 1351814400000: 2000, 1351900800000: 3000 })
```

A list of tuples can also be provided

```python
series = TimeSeries([ (1351728000000, 1000), (1351814400000, 2000), (1351900800000, 3000) ])
```

Using `zip()` may improve readability

```python
timestamps = [ 1351728000000, 1351814400000, 1351900800000 ]
values = [ 1000, 2000, 3000 ]
series = TimeSeries(zip(timestamps, values))
```

The `TimeSeries` class provides some getters

```python
print series.points
# => [ (1351728000000, 1000), (1351814400000, 2000), (1351900800000, 3000) ]

print series.timestamps
# => [ 1351728000000, 1351814400000, 1351900800000 ]

print series.values
# => [ 1000, 2000, 3000 ]

print series.interval
# => 86400000

print series.dates
# => [ datetime(2012, 11, 1), datetime(2012, 11, 2), datetime(2012, 11, 3) ]

print len(series)
# => 3

print series[1351728000000]
# => 1000
```

`TimeSeries` instances support the operators `+`, `-`, `*`, `/` or `**`.

```python
series_a = TimeSeries({ 1351728000000: 1000, 1351814400000: 2000 })
series_b = TimeSeries({ 1351728000000: 3000, 1351814400000: 4000 })

print series_a + series_b
# => TimeSeries({ 1351728000000: 4000, 1351814400000: 6000 })
```

Scalar operands are also supported

```python
clicks = TimeSeries({ 1351728000000: 40, 1351814400000: 100 })
impressions = TimeSeries({ 1351728000000: 1000, 1351814400000: 2000 })

ctr = clicks / impressions * 100

print ctr
# => TimeSeries({ 1351728000000: 4, 1351814400000: 5 })
```

## Transformations

Time series can be transformed using a custom mapper function. 

```python
series = TimeSeries({ 1351728000000: 10, 1351814400000: 20 })

pow2 = series.map(lambda y: y ** 2)

print pow2.points
# => [ (1351728000000, 100) (1351814400000, 400) ]
```

The `map()` method returns a `TimeSeries` instance.

## Trends

Note: `numpy` is required.

To calculate a linear trend for a series

```python
trend_series = series.trend()
```

The `trend()` method returns a `TimeSeries` instance.

To calculate a quadratic trend

```python
trend_series = series.trend(order=TimeSeries.QUADRATIC)
```

`order` can also be `TimeSeries.CUBIC`, `TimeSeries.QUARTIC` or a user-specified number in order to calculate a Nth order polynomial.

## Moving averages

Note: `numpy` is required.

A simple moving average can be calculated with a custom window size.

```python
moving_average = series.moving_average(3)
```

The `moving_average()` method returns a `TimeSeries` instance.

Additional moving average strategies (weighted, exponential, etc.) may be supported in future.

## Decomposition

Note: `rpy2`, `R` and the R `forecast` package are required. See the **Setting up R** section for more information.

A series can be broken down into seasonal, trend and residual components using `decompose(freq)` which uses the STL (Seasonal Decomposition of Time Series by Loess) algorithm.

A `frequency` argument must be passed to `decompose()` in order to hint at the seasonal aspect of the series. For example, a series with an interval of one day which shows weekly seasonality would have a `frequency` of **7**. Note that the series must contain at least two full periods.

The `decompose()` method returns a `DataFrame` instance with three frames *seasonal*, *trend* and *residual*.

```python
series = TimeSeries({ 1: 100, 2: 200, 3: 100, 4: 200, 5: 100 })

decomposed = series.decompose(2)

decomposed = decomposed.round()
# or, round(decomposed) in py3k

print decomposed.seasonal.values
# => [ -50, 50, -50, 50, -50 ]

print decomposed.trend.values
# => [ 150, 150, 150, 150, 150 ]

print decomposed.residual.values
# => [ 0, 0, 0, 0, 0 ]
```

## Forecasting

Note: `rpy2`, `R` and the R `forecast` package are required. See the **Setting up R** section for more information.

Values beyond the end of the series can be forecasted using the `forecast()` method. A `frequency` argument should be provided to the function as a keyword arg in order to hint at the period of the series.

To forecast 10 values using ARIMA (Autoregressive integrated moving average)

```python
forecast = series.forecast(10)
```

The `forecast()` method returns a `TimeSeries` instance.

To forecast using exponential smoothing

```python
forecast = series.forecast(10, method=TimeSeries.ETS, frequency=7)
```

## Plotting

Note: `matplotlib` is required.

To plot a `TimeSeries` instance

```python
series.plot()
```

The `plot()` method accepts an optional `label` argument.

## Data Frames

The `DataFrame` class is used to hold a group of `TimeSeries` instances. The `DataFrame` behaves like a dictionary.

```python
series = TimeSeries({ 1351728000000: 1000, 1351814400000: 2000, 1351900800000: 3000 })
trend = series.trend()

data = DataFrame(series=series, linear_trend=trend)

print data['linear_trend'].points
# => [ 1000, 2000, 3000 ]
```

`getattr` syntax is also supported

```python
print data.linear_trend.points
# => [ 1000, 2000, 3000 ]
```

DataFrames support the `trend()` and `forecast()` methods and will return a new DataFrame with the specified transformation applied to each series.

```python
data = DataFrame(pageviews=pageview_series, visitors=visitor_series)
forecasted = data.forecast(10)

print forecasted.pageviews
```

To plot all time series in the data frame

```python
data.plot()
```

To plot each time series in a separate panel

```python
data.plot(overlay=False)
```

## Setting up R

The timeseries library relies on an [R](http://www.r-project.org/) package, [forecast](http://robjhyndman.com/software/forecast/), for much of the time series analysis functionality. The `rpy2` python package is used as an interface to R.

Mac users can install R using

```bash
$ brew install gfortran r
```

The `forecast` package can be installed using

```bash
$ R -e 'options("repos"="http://cran.us.r-project.org")' -e 'install.packages("forecast")'
```

The `rpy2` package can be installed through PyPi

```bash
$ pip install rpy2
```