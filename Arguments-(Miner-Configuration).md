##SWARM Arguments##

Miner arguments are added to either ```swarm```(UNIX), ```SWARM.bat```(Windows), or on miner flight sheet in extra config arguments box (HiveOS).

### HIVEOS ###

No launch necessary. HiveOS launched program for you. You simply need to add arguments to your flight sheet. If you are lost on which arguments to use / add- both ./swarm and ./swarm.bat have "cheat" sheet of starting arguments.

### Linux ###

Open swarm file, and edit with arguments. There is a cheat sheet inside file for bare minimum arguments. Next you launch SWARM. It is HIGHLY ADVISED if you want to use ALL features of SWARM, to use ``sudo ./swarm`` and launch as root.

### Windows ###

Open SWARM.bat file, and edit arguments. Launch the .bat file. SWARM will handle the rest.

A full list of arguments is here:

### [SWARM help file for arguments](https://github.com/MaynardMiner/SWARM/blob/master/help/SWARM_help.txt) ###

### Sample Starting Arguments ###

**NOTE** All arguments in [] are meant to be selected by user. I am simply listing the common options that can be used.

``-RigName1 Swarm -Location [US/Europe/Asia] -PoolName [blockmasters,nlpool,ahashpool,blazepool,hashrefinery,phiphipool,zergpool,zpool] -Type [[AMD1] or [NVIDIA1] or [AMD1,NVIDIA2]] -Wallet1 1DRxiWx6yuZfN9hrEJa3BDXWVJ9yyJU36i -Donate .5``

If you wish to use HiveOS, add ``-Farm_Hash xxxxxxxxxxxxxxxxxxxxxxx`` , Once Background agent launches, worker should appear in HiveOS. You can then create a flight sheet for SWARM, and launch it.

Note on additional arguments for AMD:

-If you are experiencing issue with AMD:

Use ``-CLPlatform [0,1,2]``, and that may help. The issue may be that SWARM is incorrectly detecting CLplatform. However, I have had no recent reports of it doing so.