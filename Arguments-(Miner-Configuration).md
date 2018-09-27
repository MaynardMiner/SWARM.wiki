

Miner Arguments

Miner arguments are added to either ```swarm```(UNIX), ```SWARM.bat```(Windows), or MM.Hash.conf(HiveOS).

You must first specify launching the program for UNIX and Windows versions:

UNIX:

#!/bin/bash pwsh -command "&.\SWARM.ps1

Windows:

powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\SWARM-Win.ps1

HIVEOS:

No launch necessary. HiveOS launched program for you.

The next step is adding your arguments. A full list of arguments is here:

https://github.com/MaynardMiner/SWARM/blob/master/Help%20Files/SWARM_help.txt

You add the arguments, then close the "". Here is an example setup, which is the basic setup on Windows:

powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\SWARM-Win.ps1 -Timeout 1 -Delay 1 -Benchmark 180 -RigName1 Swarm -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 360 -Location US -Auto_Coin Yes -PoolName zergpool_coin,zergpool_algo,blockmasters,starpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Proxy '' -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5"

Hive OS

You simple just add arguments to extra arguments box within in your custom miner wallet on HiveOS.farm OR add it to your SWARM.[version].conf file. This is example of basic setup:

-Timeout 1 -Benchmark 180 -Delay 1 -RigName1 SWARM -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 360 -Location US -Auto_Coin Yes -PoolName zergpool_coin,zergpool_algo,blockmasters,starpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Proxy '' -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5

Launch is removed. HiveOS launched miner. You are just entering arguments.

