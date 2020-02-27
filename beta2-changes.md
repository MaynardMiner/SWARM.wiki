# SWARM BETA2 RELEASE CHANGES.

## VERY IMPORTANT

SWARM now requires latest beta version of powershell for upcoming version:

https://github.com/PowerShell/PowerShell/releases/tag/v7.0.0-rc.3

Running ``install_linux`` will update powershell. HiveOS is done automatically.

## CHANGES

* ``-Interval`` parameter is now in minutes, not seconds.
* ``-Benchmark`` parameter has been removed. Less than 5 minutes will produce inaccurate stats, more than 5 minutes is
   a waste in time. This means that ``-Interval`` ideally should be divisible by 5 (10, 15, 30, 45, etc)., but any value 
   can be accepted.
* SWARM will now by default pull stats every 300 seconds (5 minutes).
* SWARM will only switch miners if one of these conditions have been met:
  * When miners are sorted, it checks an internal stopwatch. If the stopwatch has exceeded
    the ``-Interval`` parameter in seconds, it will add all new algos/coins data to the data
    base. If it has not, it will simply refresh/add only the new data for the coins/algos being
    mined. Stats will still be written as normal every 300 seconds. For the most part- ``-Interval``
    will behave similarly.
  * If Admin trigger is activated.
  * If donate trigger is activated.
* SWARM ``-stat_algo`` and ``-stat_coin`` parameters have changed to the following options:

```
   Live (Last price pull from pool)
   Minute_10_MA
   Minute_10_EMA
   Minute_15_MA
   Minute_15_EMA
   Minute_30_MA
   Minute_30_EMA
   Hour_MA
   Hour_EMA
   Hour_4_MA
   Hour_4_EMA
   Day_MA
   Day_EMA
```

"MA" means simple moving average.
"EMA" means weighted moving average. (Smoothed, favors more recent price data in average).

* ``-Historical_Bias`` Will work with coins now, but its data will not be accurate until 24 hours
   of data has been collected.

* ``-Historical_Bias`` Will begin with using direct 24_hour pool data, as it normally has functioned.
   After 24 hours of it running, SWARM will begin to record week statistics, and ``-Historical_Bias``
   will be factored on this.

* Pool files are now outputted as .json, and their formats have changed.

* Better memory Garbage collection. Runtime memory usage has been lowered greatly.

* SWARM now uses threading to collect pool data, this reduces time to gather and sort
  data by at least 30% (Unless CPU use is high from a miner).

* Fixed Switching_Threshold to work better for coins.

* Miners using both -CoinExchange "ETH" and -Poolname "Whalesburg", SWARM will only grab ETH pricing once to help
  reduce IP bans from cryptocompare.

* This is a sample of the new stat file:

```
{
  "Live": 0.000000000100308600,
  "Actual": 0.000000000182153475,
  "Minute_10_EMA": 0.0000000001003086000000000000,
  "Minute_10_MA": 0.0000000001003086,
  "Minute_15_EMA": 0.0000000001003086000,
  "Minute_15_MA": 0.0000000001003086,
  "Minute_30_EMA": 0.0000000000992932875000000004,
  "Minute_30_MA": 0.0000000000988871625,
  "Hour_EMA": 0.0000000001012588466346153844,
  "Hour_MA": 0.00000000010143161875,
  "Hour_4_EMA": 0.0000000001950285525641026223,
  "Hour_4_MA": 0.00000000020014855,
  "Day_EMA": 0.0000000001950285525641026223,
  "Day_MA": 0.00000000020014855,
  "Avg_Hashrate": 2374828.0,
  "Pulls": 38,
  "Historical_Bias": -0.1020,
  "Start_Of_Day": "2020-02-26T18:59:45.9164036-05:00",
  "Locked": false,
  "Updated": "2020-02-27T05:13:38.0133603Z",
  "Daily_Values": [],
  "Daily_Actual_Values": [],
  "Daily_Hashrate_Values": [],
  "Live_Values": [
    0.000000000153053075,
    0.00000000015507135,
    0.000000000166373025,
    0.000000000166373025,
    0.00000000017581935,
    0.00000000017581935,
 ]
}
```

Live: The price SWARM gathered from the estimate/paying of pool at time of pull.

Active: Either 24_hourBTC for coins, or 24_hour_Actual for algorithms

MA: Simple moving average of the specified time period

EMA: Weighted moving average of the specified time period

Avg_Hashrate: Simple 288 period (day) moving average of pool hashrate

Pulls: Reference to the number of pull that have happened in the day.

Historical_Bias: Current deviation between daily estimate MA and 24_hour_actual.
If weekly values are stored, it will use weekly MA rather than 24 hour.

Start_Of_Day: Beginning of the day in UTC.

Locked: Whether or not stat is locked (future implementation)

Updated: Last time pool was successfully checked for this item

Daily_Values: container to store 7 periods (week) of Daily_MA estimates

Daily_Actual_Values: container to store 7 periods (week) of actual returns

Daily_Hashrate_Values: container to store 7 periods (week) of daily hashrate average.

Live_Values: container to store 288 periods (day) of Live estimates.