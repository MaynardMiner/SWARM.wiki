As of 1.6.2 SWARM windows version works with HiveOS to give you remote control over your windows miner.

To do so, you must do the following:

-Specify ``-Farm_Hash`` argument with your farm's farm hash.

-Specify your preferred hive mirror with ``-HiveMirror``

This will enable HiveOS stats to HiveOS website. At startup, you should see the following message:

"Saying Hello To HiveOS"

If it succeeded, miner should print its response, which should be the normal hello response you would get using HiveOS.

After miner download the background miners- A new screen will appear. This screen is SWARM's background agent. This is the screen which will post relevant stat information, that will eventually be sent to HiveOS.

Once you see this screen- Your miner is now ready for HiveOS integration.

Now you will set up a flight sheet for your worker and/or farm, specifying SWARM as the miner along with arguments you wish to use with SWARM. Then you will apply that flight sheet to your worker, like you would with any other HiveOS miner.

SWARM will notice this change, and write arguments into a file known as "newarguments.json" in ".\config\parameters" folder. It will then restart and apply those arguments. This will be done whenever you modify/change flight sheet, or rocket launch flight sheet to SWARM.