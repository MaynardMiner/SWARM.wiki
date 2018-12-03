**How do I add an algorithm to SWARM?**

The config folder is the "brain" of SWARM. To modify settings of SWARM, you want to modify those files (everyone except parameters- They are set with your arguments).

naming folder: Contains get-pool.json . This is the control file which tells SWARM what algorithms to search for, and what their name should be inputted as in SWARM. Adding/Removing to this file changes the pool search.

miners folder: This folder contains the control files for each miner. If you want to add an algorithm, you do so in the same manner the current algorithm is written. All algorithms need a commands, difficulty, naming, and oc setting, if it is null, or you will get errors.

-commands are extra arguments to miner launch.
-difficulty is what you want to set the pool difficulty to (if you want to set it).
-naming is the name you want the miner launch the algorithm as (example: "aergo:aeriumx" for enemy).
-oc settings is for oc-tuning. See "oc" folder and sample json on how to set oc.

Lastly- Since NVIDIA can divided into multiple device groups: You have to set the above for each device group you are using. If you are just using NVIDIA1 device group, then NVIDIA1 is all you need to change.
