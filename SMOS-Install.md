# SWARM on SMOS: (Will be implemented version 2.3.9)

## Installing SWARM On Simple Miner OS:

SWARM should work on any operating system. However, due to the nature of how simple mining OS works, and how it start/runs miners- I developed 'alternative' scripts that will allow SWARM to integrate with SMOS. SWARM 'modifies' the code, which does the following:

1.) Starts an instance of pwsh in order to start the script.

2.) Deliberately 'skips' over removing temp miner dir, and downloading miner again. SWARM handles this internally.

3.) modifies config.json sent by simplemining.net to set the miner path to /root/SWARM/startup.ps1.

4.) /root/swarm_mode.txt is generated. When the contents of file is "Yes", SWARM is on. "No", SWARM is off.

5.) xminer.sh is changed to xminer_old.sh, and a modified script is injected. xminer_old reverts back to xminer.sh when SWARM is off.

**Note on SWARM runtime:**
* SWARM commands are all root commands, and therefor require root privileges.
* Example: ``get stats`` should be ran as ``sudo get stats``.
* SWARM's main screen is assigned ownership by ``miner``, as SMOS normally operates.
* SWARM's other screens, such as mining screens, background agent, and oc are owned by ``sudo``.
* Running ``sudo screen -ls`` allows you to see active screen from SWARM. ``screen -r [name]`` attaches them.

Running SWARM on SMOS is fairly easy- Here is step-by-step command to do so:

### Remove Previous Versions: 

```
### Remove Previous Versions:
sudo rm -rf /root/SWARM
```

### Get SWARM from repository:

```
### Clone from repository:
cd /root
sudo git clone https://github.com/maynardminer/SWARM.git
```
**Note: SWARM MUST be cloned in /root dir.

### Run Installer
```
### Run installer:
cd SWARM
sudo ./install.sh
```

SWARM is now installed on OS. Commands can be ran, and accepted, however SWARM itself will not start- It must be activated.

## USING SWARM:

### Activating SWARM

SWARM can be turned on and off. Turning on SWARM, and the selected miner will be ignored, and SWARM will be ran instead- Using the supplied arguments/config from SMOS. While SWARM is activated: NO OTHER MINER will work! You must deactivate SWARM in order to use other miners again!

### Turning SWARM ON:

```
### Activate SWARM
sudo set_swarm on
```
When the rig is restarted- SWARM will start instead of any other miner.

### Turning SWARM OFF:

The process is identical-

```
### Deactivate SWARM
sudo set_swarm off
```

When the rig is restarted- SWARM will no longer work / run. You must set it back on to use again.

## SimpleMining.net

### Group Config

SWARM is setup just like you would any other miner. The only difference is that the miner does not matter. You can use any miner, the only thing that is important is setting the arguments. Here is a photo as example:

![alt text](https://raw.githubusercontent.com/MaynardMiner/SWARM/master/build/data/smos.png)

[photo link (To see full size)](https://github.com/MaynardMiner/SWARM/blob/master/build/data/smos.png)


## Helpful Resources:
* [SWARM Arguments](https://github.com/MaynardMiner/SWARM/blob/master/help/SWARM_help.txt)
* [Commands through ssh](https://github.com/MaynardMiner/SWARM/wiki/Commands-&-Suggested-Apps)
* [Understanding Config Directory](https://github.com/MaynardMiner/SWARM/wiki/Config-Directory)