# Introduction
This work applies a few major Time Series models to data on Larcenies available in the Asheville open data portal.

"Time series analysis comprises methods for analyzing time series data in order to extract meaningful statistics and other characteristics of the data. Time series forecasting is the use of a model to predict future values based on previously observed values." - Wikipedia https://en.wikipedia.org/wiki/Time_series

Time Series were chosen because:
- The sparsity of the data
- The desire of the author to learn more about TS
- Curiosity about how much temporal structure could predict

# Purpose
The purpose of the TS models are:
- Increase understanding of the temporal structure of the underlying phenomenon
- Look for seasonality
- Find suggestive patterns in the data
- Build a predictive TS model

# Approach
The approach is based on using the TS library from Statsmodels. Also the approach draws heavily on the material in  https://machinelearningmastery.com/introduction-to-time-series-forecasting-with-python/

# Code
The Jupyter notebooks include an exploration notebook and three TS models: AR, ARMA and ARIMA. The key models are in the exploration and ARMA notebooks. The ARMA model is predictive.

https://github.com/lotusflyer/ash_pub_safety/blob/master/initial_exploration_pub_safe.ipynb
https://github.com/lotusflyer/ash_pub_safety/blob/master/ash_lar_arma_model.ipynb

# Results / Conclusions

Based on this preliminary analysis we are finding

## Exploration

1. 27,657 larceny incidents from 2005 to 2018
2. A weak upward trend
3. A yearly seasonal cycle
4. Of 38 extra larcenies in the worst periods
5. A seasonal peak of July 31st
6. A similar seasonal cycle for burglaries
7. A similar peak of July 31st
8. Is it related to "Bele Chere" (last weekend of July)?

## ARMA Predictive Modeling

1. Successfully built an ARMA model with a lag of 12
2. Able to predict coming months
3. Model decays as you go further out





