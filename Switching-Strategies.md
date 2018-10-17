Switching strategies:

**NOTE as of 10/17/2018- There are currently no pools capable of auto-coin switching. However, I leave this wiki up as the code is still available within SWARM.**

-If your strategy is to mine the newest price calculation available from each pool: Default setting are best settings.

-If you like mining whatever price is highest, no matter what it is:

``-Favor_Coins No``
``-StatCoin Minute_5``
or
``-StatCoin Minute_10``

If you like mining longer periods (10+ min):

``-Auto_Coin No``
``-StatAlgo Hour``

If you want daily switches:

``-Auto_Coin No``
``-StatAlgo Day``
or
``-StatAlgo Week``

If you want legacy mode (most common script miners):

``-Auto_Coin No``
``-StatAlgo Day``

Legacy Hybrid:

``-Auto_Coin Yes``
``-Favor_Coins No``
``-Stat_Algo day``
``-Stat_Coin Minute_10`` (to catch pumps)

These are probably the best combinations, depending on your ideal strategy.

Each one has merits and flaws, and ultimately the bottom line is based on luck and price action, and whether or not the market is moving favorably with your strategy.