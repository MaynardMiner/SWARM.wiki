As of 1.6.2 SWARM windows version works with HiveOS to give you remote control over your windows miner.

Dependencies:

Windows USERS: SWARM now requires latest .NET and Powershell Core:

    https://github.com/PowerShell/PowerShell/releases

    https://dotnet.microsoft.com/download/dotnet-framework/net472

**SUPER IMPORTANT NOTE!! READ THIS:**

**Swarm is a STANDALONE miner. You DO NOT run with HiveOS windows! HiveOS windows is NOT needed. SWARM gathers all of the needed data and statistics required for HiveOS on its own. It is nearly as expansive as HiveOS in linux as far as stats.**

To start SWARM and synchronize with HiveOS- You must do the following:
 
Open .bat file:

-Specify ``-Farm_Hash`` argument with your farm's farm hash. See HiveOS website on how to attain your account's farm hash.

-Adjust/modify remaining arguments to your specifications.

This will enable HiveOS stats to HiveOS website. At startup, you should see the following message:

"Saying Hello To HiveOS"

If it succeeded, miner should print its response, which should be the normal hello response you would get using HiveOS. It will state is it using default flight sheet, which is Claymore. This is a good sign. It means it has successfully registered your rig as a worker!

SWARM's main logo will appear, and then another window will open- This is agent window that works independently of SWARM to gather stats and information for HiveOS. It does not close when SWARM closes, because this way you can still communicate with HiveOS's server. Once this window is open- There is now communication between SWARM and HiveOS.

Now you will set up a flight sheet for your worker and/or farm, specifying SWARM as the miner along with arguments you wish to use with SWARM. Then you will apply that flight sheet to your worker, like you would with any other HiveOS miner. See HiveOS install wiki here on how to set it up: https://github.com/MaynardMiner/SWARM/wiki/HiveOS-Unix-Install.

SWARM will notice this change, and write arguments into a file known as "newarguments.json" in ".\config\parameters" folder. It will then restart and apply those arguments. This will be done whenever you modify/change flight sheet, or rocket launch flight sheet to SWARM.