# SWARM on SMOS: (Will be implemented version 2.3.9)

## Installing SWARM On Simple Miner OS:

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