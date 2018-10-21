As of 1.6.2 SWARM windows version works with HiveOS to give you remote control over your windows miner.

To do so, you must do the following:

-Specify ``-HiveID`` which is work ID (can be found in settings of worker after creating one).

-Specify ``-HivePassword`` which is same as above

-Specify your preferred hive mirror with ``-HiveMirror``

This will enable HiveOS stats to HiveOS website. At startup, you should see the following message:

"Saying Hello To HiveOS"

If it succeeded, miner should print its response, which should be the normal hello response you would get using HiveOS.

After miner download the background miners- A new screen will appear. This screen is SWARM's background agent. This is the screen which will post relevant stat information, that will eventually be sent to HiveOS.

Once you see this screen- Your miner is now ready for HiveOS integration.

The worker should now be present on HiveOS's website, however the stats should be n/a at this point. That is because there is no flight sheet set on the website for the worker.

At this point, you would now follow the instructions for HiveOS Unix install wiki, which includes building a custom miner flight sheet for SWARM.

Once you have successfully set and rocket launched the flight sheet- The stats should then begin to start to show on HiveOS.