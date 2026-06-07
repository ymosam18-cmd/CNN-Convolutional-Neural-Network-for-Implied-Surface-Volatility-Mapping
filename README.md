# CNN-Convolutional-Neural-Network-for-Implied-Surface-Volatility-Mapping
In this Project,I tried to have the understanding of the Implied volatility,here discussed about the options , volatility smile ,skew and surface and using the python libraries, make the volatility surface and compared the surface between strike based and moneyness based but found the moneyness based way good,using the multiple expires,option chain
1. Data Representation (The Grid)
Instead of processing individual numbers, the options market data is converted into a 2D Matrix Grid.
X-Axis: Option Strike Prices
Y-Axis: Option Expiries (Time to Maturity)
Pixel Value (Intensity): Implied Volatility (IV) value. This turns financial numerical data directly into a "topographic image" or volatility surface.
First I made the volatility surface with the strike prices but not found this way much useful and then switched and moneynesstried the moneyness based method and calculation, where moneyness stands for strike/spot prices.
Then studied the Implied volatility changes with the strike and expiry, dealt with IV problem and its uses in the call and put options .
Here in the Use of IV and making it use in the call and put options , there breakeven point played an important role . Breakeven is the point we get by Strike price - premium.
