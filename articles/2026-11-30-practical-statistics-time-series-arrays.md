# Small Arrays, Big Questions: Practical Statistics for Time-Series Data

A price series can look calm right up to the moment a single jump changes the story. A mean alone may miss that jump; a standard deviation may summarize its size without explaining when it occurred. Statistical tools help turn sequences of measurements into useful summaries, but only when we know exactly what they summarize.

The selected passage introduces NumPy and SciPy techniques for financial time series: returns, measures of central tendency and spread, distribution shape, relationships between assets, and rolling summaries. These methods also apply to lab measurements, service latency, manufacturing telemetry, and other ordered data. The central engineering lesson is broadly useful: calculations are easy to run, while choosing the right definition and interpreting the result take care.

## Begin with the quantity you want to describe

A time series is a sequence of observations, usually recorded in time order. For prices $P_0, P_1, \ldots, P_n$, a simple return between adjacent observations is

$$
r_t = \frac{P_t-P_{t-1}}{P_{t-1}} = \frac{P_t}{P_{t-1}}-1.
$$

The denominator is the earlier price. This makes the return relative to the starting value of that interval, rather than a raw price difference. In NumPy, `np.diff(prices)` computes adjacent differences, and `prices[:-1]` supplies the corresponding earlier prices. The arrays have matching lengths of $n$.

Returns are not the only sensible input. For a temperature sensor, the useful series might be raw temperatures or changes from a baseline. For a web service, it might be request durations or per-minute error rates. A statistic is only as meaningful as the data series and units supplied to it.

## A worked example, calculated from end to end

Consider four consecutive closing prices: $100$, $110$, $99$, and $108.90. The three simple returns are

$$
r_1=\frac{110-100}{100}=0.10,\qquad
r_2=\frac{99-110}{110}=-0.10,\qquad
r_3=\frac{108.90-99}{99}=0.10.
$$

As percentages, these are $10\%$, $-10\%$, and $10\%$. Their arithmetic mean is

$$
\bar r = \frac{0.10-0.10+0.10}{3}=0.033333\ldots,
$$

or about $3.33\%$ per interval. The median is $0.10$, since the sorted returns are $-0.10$, $0.10$, and $0.10$. The mean and median answer different questions: the mean balances all observations, while the median is the middle observation after sorting.

For the population variance, use the average squared deviation from the mean. The deviations are $1/15$, $-2/15$, and $1/15$. Therefore,

$$
\sigma^2=\frac{(1/15)^2+(-2/15)^2+(1/15)^2}{3}
=\frac{6/225}{3}=\frac{2}{225}\approx0.0088889.
$$

The population standard deviation is $\sqrt{2/225}\approx0.09428$, or about $9.43$ percentage points. This is a spread measure, not a forecast and not a statement that future returns will fall within a particular range.

There is a useful compounding check. The price ratio from the first observation to the last is $108.90/100=1.089$, giving a total return of $8.9\%$. Multiplying the interval growth factors confirms it: $1.10\times0.90\times1.10=1.089$. Adding the returns gives $10\%$, which is not the compounded total. This distinction matters whenever observations cover multiple periods.

In NumPy, `np.mean`, `np.median`, `np.var`, and `np.std` compute these common summaries. By default, `np.var` and `np.std` use the population convention, dividing by the number of observations. If the values are a sample used to estimate a larger population, a sample variance convention may be more appropriate. NumPy exposes this choice through `ddof`; for example, `np.var(values, ddof=1)` divides by $N-1$. Record the convention so a result can be reproduced and compared fairly.

## Shape, relationships, and windows

Mean and standard deviation do not describe every feature of a distribution. Skewness summarizes asymmetry, while kurtosis summarizes aspects of tail weight relative to a reference distribution. The passage uses SciPy's `skew` and `kurtosis` alongside NumPy. These functions have options that affect conventions, including bias correction and whether kurtosis is reported as excess kurtosis. Check those settings before comparing outputs. A positive kurtosis value by itself does not establish that extreme events are likely, nor does a sample reliably reveal the tails of a complex process.

For paired series, covariance indicates whether two variables tend to move together in the same or opposite directions, in units that depend on both variables. Correlation rescales the association to the interval from $-1$ to $1$. A correlation near $1$ indicates strong positive linear association in the observed data; it does not prove that one series causes the other. NumPy's `np.cov` and `np.corrcoef` calculate these summaries. Note that `np.cov` defaults to a sample covariance convention, unlike `np.var`'s default population convention. Align observations by time before calculating either measure.

A rolling statistic applies a calculation to successive windows. A five-observation moving average, for example, has one output for each complete group of five consecutive values. With $N$ observations and window size $w$, a valid-window result has $N-w+1$ values. `np.convolve` can calculate a moving average using weights of $1/w$; a loop over slices can calculate a rolling standard deviation. Rolling summaries retain some time structure that a single overall average discards, but they also depend on window size. A short window reacts quickly and can be noisy; a longer one smooths more and can obscure brief changes.

## Where these methods help, and where they mislead

A finance team might compare return variability across assets, estimate how two return series moved together during a historical period, or plot rolling means to inspect changing levels. In a laboratory, the same operations can summarize repeat measurements, compare paired instruments, and reveal drift through rolling statistics. An observability team can calculate latency summaries by time window to see when service behavior changed. Across these settings, a summary supports investigation. It does not replace domain knowledge or explain why a change occurred.

Several assumptions and pitfalls deserve explicit checks:

- **Data quality:** Confirm timestamps, units, ordering, duplicate records, and whether a price is adjusted for events such as splits. A clean formula cannot repair a misaligned or incorrectly defined input.
- **Missing and nonfinite values:** Decide how to handle missing observations, `NaN`, and infinity before calculation. NumPy functions such as `np.mean` can propagate `NaN`; silently dropping data can also change the population being described.
- **Dependence over time:** Consecutive observations may not be independent. A standard deviation is still a descriptive calculation, but familiar statistical interpretations may require additional assumptions.
- **Window boundaries:** A valid rolling window omits the first $w-1$ positions because there are not yet enough observations. Label results with the right timestamps and account for that shorter output.
- **Small samples and changing processes:** A few observations give an unstable picture of distribution shape or association. A historical summary may also stop being representative when the process changes.
- **Units and conventions:** Variance is measured in squared units; standard deviation is in the original units. State whether variance is population or sample, and whether returns are simple or logarithmic.

The passage presents these functions as efficient tools for analysis. The practical extension is to treat their output as a compact description of the supplied data, not as an automatic investment decision, risk guarantee, or causal explanation.

## Exercises with short answers

1. A sensor records values $4, 6, 8$. What are the mean and median? **Answer:** Both are $6$.
2. A price rises from $50$ to $55$. What is the simple return? **Answer:** $(55-50)/50=0.10$, or $10\%$.
3. How many valid rolling means come from $12$ observations with a window of $4$? **Answer:** $12-4+1=9$.
4. If two measurements have correlation $-1$, can you conclude one causes the other? **Answer:** No. Correlation describes an observed linear relationship, not causation.

Good statistical work is not a race to calculate the most metrics. Start with a clear question, define the data and conventions, calculate a checkable summary, then keep the conclusion within what the calculation can support.

---

Published 2026-11-30.

**Source:** Python Libraries for Finance_ Power Precision -- Publishing, Reactive & Van Der Post, Hayden -- 2024 -- Reactive Publishing, section **0.00806452 0.008 0.00793651 0.00787402 0.0078125 ]**.

This is an original explanatory note; the source book is not redistributed.
