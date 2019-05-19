# Initializing / Starting OC Tuning #

The first step to enabling OC Tuning, is to set your default settings. Default settings are used when there is no specific algorithm profile available. It also enables OC Tuning altogether.

Leave "Cards": "" To not use OC tuning, or to turn it off.

For Cards: Enter as shown below in "Cards" example P-Model Cards Must Be Specified As Such: P106-100 P106-090 P104-100 P102-100 If you require more p-model cards- Contact Developer.

## NVIDIA Example
```
{ 
  "Cards": "1070 1070 1070 1050ti 1050ti 1050ti 1070 1050ti 1050ti 1070 1070 1050ti 1050ti" 
```

If Cards Is Not Empty: Defaults MUST Be Specified For ALL Cards! You cannot leave blank! "default" is settings used for algorithms left without any oc settings. Have "Cards" set will essentially "turn on" OC-Tuning.

```
"default_NVIDIA1": {
     "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
     "Core": "100 100 100 100 100 100 100 100 100 100 100 100 100", 
     "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
     "Fans": "75 75 75 75 75 75 75 75 75 75 75 75 75"
     } 
```

You may elect to use only 1 value, which will set all cards to that value:

```
"default_NVIDIA1": {
     "Power": "150", 
     "Core": "100", 
     "Memory": "100"
     "Fans": "75 75 75 75 75 75 75 75 75 75 75 75 75"
     } 
```

Here is a sample for Multiple device groups: 

``-Type NVIDIA1,NVIDIA2 -GPUDevices1 0,4 -GPUDevices2 1,2,3``

```
    "Cards": "1080ti 1070 1070 1070 1080ti",  ##List all cards
    "default_NVIDIA1": {
        "Power": "175 175",    ## Cards For NVIDIA1, which is 0,4
        "Core": "100 100",
        "Memory": "1000 1000",
        "Fans": "80 80"
    },
    "default_NVIDIA2": {
        "Power": "150 150 150",   ## Cards for NVIDIA2, which is 1,2,3
        "Core": "100 100",
        "Memory": "1000 1000",
        "Fans": "80 80"
    },
```

Again, setting one value will set all cards in that group to specified value:

``-Type NVIDIA1,NVIDIA2 -GPUDevices1 0,4 -GPUDevices2 1,2,3``

```
    "Cards": "1080ti 1070 1070 1070 1080ti",  ##List all cards
    "default_NVIDIA1": {
        "Power": "175",    ## Cards For NVIDIA1, which is 0,4
        "Core": "100",
        "Memory": "1000",
        "Fans": "80"
    },
    "default_NVIDIA2": {
        "Power": "150",   ## Cards for NVIDIA2, which is 1,2,3
        "Core": "100",
        "Memory": "1000",
        "Fans": "80"
    },
```

## AMD Example (Linux). ##

This is identical to HiveOS aggressive overclocking:

```
{ 
  "Cards": "RX580 RX580 Vega56 Vega64" 
```

```
    "default_AMD1": {
        "dpm": "5 5 5 5",
        "v": "925 925 1100 1100",
        "core": "1150 1150 1250 1250",
        "mem": "1200 1200 1100 1100",
        "mdpm": "2 2 3 3",
        "fans": "75 75 80 80"
    }
```

Note: Singular values CAN be used.

## AMD Example (Windows):

AMD Windows works differently:

CPU And Memory voltages are set across all P-States by default. You have three methods in which you can set overclock:

### Method 1: by dpm

By specifying dpm, SWARM will use that P-State voltage as reference, and will set all voltages to the same voltage as state. By using-

```
dpm: 5 5 5 5
```

P-states 1-7 will use the same voltage as P-State 5. If you do not wish to use this method. DO NOT SET dpm!

### Method 2: By Core Memory and Mdpm:

```
example:

core: 1200 1200 1200 1200
memory: 1100 1100 1000 1100
mpdm: 2 2 2 2
```

With this setting, you are setting the Core Clock for all P-States to 1200. You are setting Memory Clock for all P-States to 1100. You are setting all memory P-States to use the same voltage as Memory P-State 2.

### Method 3:

You can set memory voltage and memory frequency together using ";". This does not work in HiveOS!

```
example:

dpm:
v: "825 825 825 825 825 825",
core: "1150 1150 1150 1150 1150 1150",
memory: "2000;775 2000;775 2000;775 2000;775 2000;775 2000;775",
mdpm: "",
```

-Sets Core voltage for all states to 825
-Sets Core Clock to all states to 1150
-Sets Memory Clock to all states to 2000
-Sets Memory Voltage to all states to 775

(Note: This method cannot be used in HiveOS, due to the ";" that is used.)

### Fan Settings

You can set the Fan level for each Fan State, as per HiveOS operation.
Optionally- You can set a fan curve by using a ";" between each value. This does not work in HiveOS.
The temperatures for the states are preset to a reasonable default which is:

```
     P0: 55C P1: 60C P2: 65C P3:68C P4:70C
```

So when P0 temperature is reached 55C the fan speed will be set to the first value, when 60C to the second value and so on. You can set one value for all GPUs or distinct values for each GPU.

```
    Full example which is working okay for RX580:

    "default_AMD1": {
      "dpm": "",
      "v": "825 825 825 825 825 825",
      "core": "1150 1150 1150 1150 1150 1150",
      "memory": "2000;775 2000;775 2000;775 2000;775 2000;775 2000;775",
      "mdpm": "",
      "fans": "20;30;50;65;80", ## Works for all cards
      "target_temps": "60 60 60 60 60 60"  ## This parameter is manually added, but can be used.
    }
```

```
Another Working Example, using HiveOS Compatible Settings:

    "default_AMD1": {
      "dpm": "",
      "v": "825 825 825 825 825 825",
      "core": "1150 1150 1150 1150 1150 1150",
      "memory": "2000 2000 2000 2000 2000 2000",
      "mdpm": "2 2 2 2 2 2",
      "fans": "80 80 80 80 80 80", ## Works for all cards
    }

Note: Regardless of checking "Aggressive OC: Aggressive settings will ALWAYS be used.
```


ETHPill for dagger algos:

```
"ethash": {
    "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75",
    "Core": "100 100 100 100 100 100 100 100 100 100 100 100 100",
    "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000",
    "ETHPill": "Yes",
    "PillDelay": "1"
  },
```

For Algorithms: They are located within each miner.json in the miners folder.
You can choose to leave blank, such as below: If you do, MM.Hash will use "default" settings above.

```
  "aergo": { 
    "Power": "", 
    "Core": "", 
    "Memory": "" 
   } 
```

If you wish to only modify power- You MUST specify core and memory as well: "stock" profile is 0

```
  "aeon": { 
  "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
  "Core": "0 0 0 0 0 0 0 0 0 0 0 0 0", 
  "Memory": "0 0 0 0 0 0 0 0 0 0 0 0" 
  }
``` 


If you want to modify core or memory- You MUST modify BOTH, even if you wish to leave at default. "stock" profile is 0. Power could be left empty- but it will be set to the previous algorithm...So The best method is to always specify power to be safe.

```
  "allium": { 
    "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
    "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
    "Memory": "0 0 0 0 0 0 0 0 0 0 0 0 0" 
   } 
```

Here is a full example of all three settings in use:

```
  "balloon": { 
    "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
    "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
    "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
} 
```


Note for Previous Windows users: Unix memory settings operate differently: Times your previous windows settings by two to get same settings for unix.

Memory below is +1000, that would be +500 in Windows.

```
  "bitcore": { 
  "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
  "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
  "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
   } 
```

These settings can be changed while miner is running. If you are using HiveOS: You WILL not see oc settings applied, there is no api for OC settings

To veiw oc settings remotely- Use ```get-oc``` command.


```
  "blake2s": { 
    "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
    "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
    "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
} 
```

Note On 'get-oc' command. OC settings are applied just before miner launch. 'stats' and 'active' are refreshed AFTER miner launch. so depending on what phase of miner launch you are on: they may be different. If they are, wait 20 seconds, and check again to confirm they match.

```
  "c11": { 
  "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
  "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
  "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
}
```

oc-settings are applied during the start of "logdata" screen. The only way to see it operate is to quick swith to the screen when "clearing screen" comes up on MM.Hash.

```
  "cryptonight": { 
  "Power": "150 150 150 75 75 75 150 75 75 150 150 75 75", 
  "Core": "125 125 125 100 100 100 125 100 100 125 125 100 100", 
  "Memory": "1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000 1000" 
} 
```

FOR WINDOWS (as of 1.9.4):

-"dpm" "mpdm" does not specify the p-states in Windows- It is the voltage:

   "mdpm" of 950 will specify a mem voltage of 950 in Windows
   "dpm" of 900 will specify a core voltage of 900 in Windows.
            You must specify dpm and mdpm in windows!

-For windows: Setting V is setting power target. The scheme to do so is as followed:
     
     -2 means negative
     -1 means positive
     -number proceeding 1 or 2 is the setting.

     Example
     V: 222 means you are setting a power target of -22%
     V: 122 means you are setting a power target of +22%
                 You Must use 1 or 2!

For Windows- Voltages will be applied to the last state, aggressive undervolting is ignored- Power Targets Can.
Linux version will aggressively undervolt by default.

SUPER IMPORTANT!!!

Miners in SWARM for AMD are not like ethash and cryptonight. You will experience constant failures
and crashing if you attempt to undervolt a lot. It is highly reccommended to start at default settings,
and then adjust your oc accordingly.

SWARM will gather card model, and if it returns a p3 memory state- It will choose that state in windows. All
other cards will choose p2 memory state.


FOR LINUX:

Works as HiveOS intended. All parameters will OC accordingly.
     SWARM does not support Vega OC yet for HiveOS!

