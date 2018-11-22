

Miner Arguments

Miner arguments are added to either ```swarm```(UNIX), ```SWARM.bat```(Windows), or MM.Hash.conf(HiveOS).

You must first specify launching the program for UNIX and Windows versions:

UNIX:

#!/bin/bash pwsh -command "&.\swarm.ps1

Windows:

powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\swarm.ps1

HIVEOS:

No launch necessary. HiveOS launched program for you.

The next step is adding your arguments. A full list of arguments is here:

https://github.com/MaynardMiner/SWARM/blob/master/help%20files/SWARM_help.txt

You add the arguments, then close the "". Here is an example setup, which is the basic setup on Windows:

powershell -version 5.0 -noexit -executionpolicy bypass -windowstyle maximized -command "&.\swarm.ps1 -Timeout 1 -Benchmark 180 -RigName1 Swarm -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 360 -Location US -PoolName blockmasters,starpool,nlpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5 -HiveUser XXXXXX -HivePassword XXXXXX -HiveMirror https://api.hiveos.farm"

Hive OS

You simply just add arguments to extra arguments box within in your custom miner wallet on HiveOS.farm OR add it to your SWARM.[version].conf file. This is example of basic setup:

-Timeout 1 -Benchmark 180 -RigName1 SWARM -StatsInterval 1 -Currency USD -CoinExchange LTC -Interval 360 -Location US -PoolName nlpool,blockmasters,starpool,ahashpool,blazepool,hashrefinery,phiphipool,zpool -Proxy '' -Type NVIDIA1 -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -PasswordCurrency1 BTC -Donate .5

Launch is removed. HiveOS launches miner. You are just entering arguments.

