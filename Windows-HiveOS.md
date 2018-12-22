As of 1.6.2 SWARM windows version works with HiveOS to give you remote control over your windows miner.

**SUPER IMPORTANT NOTE!! READ THIS:**

**Swarm is a STANDALONE miner. You DO NOT run with HiveOS windows! HiveOS windows is NOT needed. SWARM gathers all of the needed data and statistics required for HiveOS on its own. It is nearly as expansive as HiveOS in linux as far as stats.**

To start SWARM and synchronize with HiveOS- You must do the following:
 
Open .bat file:

-Specify ``-Farm_Hash`` argument with your farm's farm hash. See HiveOS website on how to attain your account's farm hash.

-Specify your preferred hive mirror with ``-HiveMirror``. If you are unsure of which mirror to use, just use the default mirror in the SWARM.bat file.

-Adjust/modify remaining arguments to your specifications.

This will enable HiveOS stats to HiveOS website. At startup, you should see the following message:

"Saying Hello To HiveOS"

If it succeeded, miner should print its response, which should be the normal hello response you would get using HiveOS. It will state is it using default flight sheet, which is Claymore. This is a good sign. It means it has successfully registered your rig as a worker!

After SWARM has downloaded the background miners and built itself- A new screen will appear. This screen is SWARM's background agent. This is the screen which will post relevant stat information, that will eventually be sent to HiveOS. This screen is what sends/receives information to/from HiveOS.

Once you see this screen- Your miner is now ready for HiveOS integration.

Now you will set up a flight sheet for your worker and/or farm, specifying SWARM as the miner along with arguments you wish to use with SWARM. Then you will apply that flight sheet to your worker, like you would with any other HiveOS miner. See HiveOS install wiki here on how to set it up: https://github.com/MaynardMiner/SWARM/wiki/HiveOS-Unix-Install.

SWARM will notice this change, and write arguments into a file known as "newarguments.json" in ".\config\parameters" folder. It will then restart and apply those arguments. This will be done whenever you modify/change flight sheet, or rocket launch flight sheet to SWARM.