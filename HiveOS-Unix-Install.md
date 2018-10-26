**Remote Install On Hive**

Simple Install Instructions (HIVEOS):

Important note: SWARM currently only supports Hiveos stable image. SWARM can do most recent nvidia drivers if ``-Cuda 10`` is specified.

18.10 AMD drivers recommended.

This is an example of how to remote install/update miner. It is the fastest way to get going. Simply enter tar.gz file name from latest release. Then insert link for tar.gz. Next in wallet/worker templates enter 'blah'. Lastly, your setup arguments go in the last box, labeled extra config arguments. After that, you are are good to go! See wiki on proper argument use. Here is a photo of setup:

Coin/Wallet is irrelevant. You can basically enter whatever you want. Then navigate to custom miner:

![alt text](https://raw.githubusercontent.com/MaynardMiner/MM.Hash/master/Build/Data/First_Step.png)

From there you should see this window. Pool and URL are setup with arguments. However, Hive 2.0 requires those fields to not be empty. You can simply enter anything there. See photo below on how to setup miner. Just insert the name of the latest release, and the release tar.gz file link. Then insert your arguments in the bottom box:

SAMPLE ARGUMENTS:

https://github.com/MaynardMiner/SWARM/blob/master/SWARM.conf.sample

FULL ARGUMENT LIST:

https://github.com/MaynardMiner/SWARM/blob/master/Help%20Files/SWARM_help.txt

![alt text](https://raw.githubusercontent.com/MaynardMiner/MM.Hash/master/Build/Data/Second_Step.png)

**Setup Dependencies (Ubuntu/Unix)**

BELOW IS FOR INSTALLING ON A UNIX SYSTEM OTHER THAN HIVE, OR IF YOU HAVE ISSUES INSTALLING THE HIVEOS VERSION:

SWARM requires two further dependencies (beyond dependencies required for background miners- See their github to determine them).

Screen:

``sudo apt-get install screen``

Installing Powershell:

``wget https://github.com/PowerShell/PowerShell/releases/download/v6.1.0/powershell-6.1.0-linux-x64.tar.gz -O 
/tmp/powershell.tar.gz``

``sudo mkdir -p /opt/microsoft/powershell/6.1.0``

``sudo tar zxf /tmp/powershell.tar.gz -C /opt/microsoft/powershell/6.1.0``

``sudo chmod +x /opt/microsoft/powershell/6.1.0/pwsh``

``sudo ln -s /opt/microsoft/powershell/6.1.0/pwsh /usr/bin/pwsh``

``sudo rm -rf /tmp/powershell.tar.gz``

**If you are using Ubuntu/Unix:**

Open ```swarm``` file. Edit arguments as necessary.

Install swarm commands:

```sudo ./install.sh```

Note: Depending on flavor, you may have to open ./install.sh and modify commands as necessary to make it work.

Launching Swarm:

```./swarm``` (not as ROOT)

**PRO-TIPS**

Important note:

You do not have to do Auto-Coin switching. Change -Auto_Coin from Yes to No in configuration file. MM.Hash will operate in legacy mode, using only algorithm switching.

-`nautilus` is a great app to navigate through files. I recommend installing.

-`gedit` will allow you to open a text editor to modify files easier for .conf and miners files. I recommend installing.

-Interval is how long the miner waits until switching. The ideal goal is to finish mining around every 5 minutes. That means slower computers should time the amount of time MM.Hash takes to load the database, and then adjust accordingly.

-If you are not using miner or pool: To decrease load times, remove them from the CoinPools and Miners-Linux folder respectively.

-GPUDevices parameter can help divide miner if you are using different model NVIDIA gpus. However stats are only recorded by whatever miner NVIDIA1 has open.

-Read benchmarking help file. MM.Hash will "turn off" algorithms and coins when it records 0 hashrate during benchmarking after three failed attempts. It will also note when timeouts occurs in your backup folder. This is done due to the instability of auto-coin mining.

-I provided individual device arguments for miners who have large rigs. If you are mining with 10+ gpus, you will likely have to use them instead of GPUDevices if you divide your rig. Older Miners such as Alexis,MSFT,krnlx will not do devices over 10. However, they will do ```GTX1080ti#1```. Claymore will require ```abcde``` for 10,11,12,13,14 gpus respectively. Again, only device group 1 will show on HiveOS.

-Nicehash and MiningPool hub are both supported. See arguments on how to add them to miner- MiningPool hub requires a username and workername. Nicehash requires their wallet, and I reccommend to use the -NiceHash_Fee argument. MiningPoolHub is a PPLNS pool, meaning the most ideal strategy is to use MPH, and only MPH if you select them.

-To view miners in background, simply open a new terminal and type:

```mine```

To see your active miner programs and their details type:

```active```

To see your stats and its details type:

```stats```