**How do I add an algorithm to SWARM?**

The config folder is the "brain" of SWARM. To modify settings of SWARM, you want to modify those files (everyone except parameters- They are set with your arguments).

naming folder: Contains get-pool.json . This is the control file which tells SWARM what algorithms to search for, and what their name should be inputted as in SWARM. Adding/Removing to this file changes the pool search.

miners folder: This folder contains the control files for each miner. If you want to add an algorithm, you do so in the same manner the current algorithm is written. All algorithms need a commands, difficulty, naming, and oc setting, if it is null, or you will get errors.

-commands are extra arguments to miner launch.
-difficulty is what you want to set the pool difficulty to (if you want to set it).
-naming is the name you want the miner launch the algorithm as (example: "aergo:aeriumx" for enemy).
-oc settings is for oc-tuning. See "oc" folder and sample json on how to set oc.

Lastly- Since NVIDIA can divided into multiple device groups: You have to set the above for each device group you are using. If you are just using NVIDIA1 device group, then NVIDIA1 is all you need to change.

**My returns are not matching what SWARM estimates, why is that?**

Swarm gathers profit data from pool websites, which they in turn gather stats from the markets they use. All of these stats are speculative in nature. SWARM is an auto-exchange miner, exchanging coins into another is the most important aspect of the process. Once a coin is discovered, it will take time for it to "mature", and confirm the transaction to the pool. This process can take time to do. During that time, the market value may have gone up or down depending on market forces. As of the past few months in which this FAQ was written, the market has been on a volatile downturn, forcing exchange profits down, as the market capital for all coins shrink.

Conversely, if the market was to turn upward- SWARM, and other auto-exchange miners would be the first to benefit, due to the fact that your coins would be exchanged higher in value than what was estimated. It is important however to emphasize that the profitability of SWARM, is dependent on the decentralized marketplace, and if you see lower returns- It may be an indication to consider buying during the "dip" rather than mining during so.