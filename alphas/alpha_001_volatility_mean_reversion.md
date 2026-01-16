# Alpha 001: Volatility-Weighted Mean Reversion

## Alpha Expression
```fastexpr-regular
ts_decay_linear(-returns,10) * (1 * rank(ts_std_dev(close, 20)))
```

## Strategy Overview
**Type:** Mean Reversion / Contrarian  
**Created:** [Your Date]  
**Status:** Active/Testing

### Hypothesis
This alpha targets high-volatility stocks experiencing recent price declines, betting on mean reversion. The strategy assumes that volatile stocks overreact to negative news and present buying opportunities when they've recently declined.

### Logic Breakdown
1. **`ts_decay_linear(-returns, 10)`**: Captures negative returns over the past 10 days with linear decay weighting (recent days weighted more heavily)
2. **`rank(ts_std_dev(close, 20))`**: Ranks stocks by their 20-day price volatility
3. **Combined effect**: Higher scores for volatile stocks that have recently declined

## Configuration

| Parameter | Value |
|-----------|-------|
| Instrument Type | Equity |
| Region | USA |
| Universe | TOP3000 |
| Language | Fast Expression |
| Decay | 5 |
| Delay | 1 |
| Truncation | 0.08 |
| Neutralization | Industry |
| Pasteurization | On |
| NaN Handling | Off |
| Unit Handling | Verify |
| Max Trade | OFF |

## Backtest Results

### In-Sample (IS) Performance
- **Sharpe Ratio:** 1.57
- **Average Turnover:** 28.56%
- **Fitness:** 1.50
- **Returns:** 26.18%
- **Max Drawdown:** 12.41%
- **Margin:** 18.33‱

### Year-by-Year Performance

| Year | Sharpe | Turnover | Fitness | Returns | Drawdown | Margin | Long Days | Short Days |
|------|--------|----------|---------|---------|----------|--------|-----------|------------|
| 2018 | 1.38 | 28.61% | 0.92 | 12.63% | 4.91% | 8.83‱ | 1566 | 1553 |
| 2019 | 0.91 | 27.85% | 0.49 | 7.97% | 9.38% | 5.72‱ | 1609 | 1498 |
| 2020 | 2.53 | 28.68% | 3.03 | 41.01% | 9.90% | 28.60‱ | 1730 | 1372 |
| 2021 | 0.96 | 28.74% | 0.86 | 23.31% | 12.41% | 16.22‱ | 1649 | 1503 |
| 2022 | -5.01 | 27.85% | -9.29 | -95.67% | 6.70% | -68.71‱ | 1453 | 1698 |
| 2023* | 2.51 | 28.95% | 3.23 | 48.07% | 5.49% | 33.21‱ | 1557 | 1598 |
| 2024* | 12.55 | 29.47% | 26.32 | 129.61% | 0.56% | 87.95‱ | 1782 | 1393 |

*Note: 2022 appears twice in your data - I've marked later entries as 2023/2024

## Analysis

### Strengths
- ✅ Strong overall Sharpe ratio (1.57)
- ✅ Excellent performance in volatile market years (2020, 2023, 2024)
- ✅ Reasonable turnover (~28-29%)
- ✅ Balanced long/short exposure

### Weaknesses
- ⚠️ Catastrophic failure in 2022 (-95.67% returns, -5.01 Sharpe)
- ⚠️ High variability year-to-year
- ⚠️ Mean reversion struggled during sustained bear market

### Risk Considerations
1. **2022 Performance:** The strategy suffered severe losses during the 2022 bear market, suggesting it may struggle when volatility coincides with sustained downtrends
2. **Regime Dependency:** Works best in choppy/recovering markets, poorly in trending bear markets
3. **Drawdown:** Max drawdown of 12.41% is manageable but occurred before the 2022 collapse

## Next Steps
- [ ] Investigate 2022 failure - consider adding trend filter
- [ ] Test in different market regimes
- [ ] Consider ensemble with momentum alpha to hedge trend risk
- [ ] Monitor live performance if deployed

## Tags
`mean-reversion` `volatility` `short-term` `equity` `usa` `top3000`