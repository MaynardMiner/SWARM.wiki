**AMD VEGA**

It is possible to mine with AMD Vega Gpu's with SWARM. With HiveOS, you would use the special Vega image. Windows requires drivers 19.1.1+.

SWARM requires no further optimization while using that image- SWARM will auto-detect, and work accordingly.

As of 1.8.1- All of the Miners in SWARM is capable of running Vega's. It is recommended however to optimize each miner in SWARM, following the guidelines of each miner, and modifying the "commands" parameters within each miner.json to do so.

Using specialty bios's has not been tested, and cannot confirm all bios's will work with all miner's in SWARM. If you have issues with a particular bios- Contact developer.

Some miners may not support Vega cards, and some may be unstable. The miners that work well for Vega are few and far in between. Contact developers directly to get support.

Overclocking in linux for Vegas are currently not supported. However, it is supported with Windows version.

Overclocking:

-CPU intensive algorithms require a reduced core clock of around 1150mhz. A good example of this is lyra2v3. If you experience crashes / miners not closing on exit: Your card is likely 'soft' crashing.

-I have safely pushed memory to 1050 mhz. The issue with overclocking memory I have noticed, is that it decreases time between thermal throttling. So increasing performance, and seeing higher hashrates will often be temporary as you will thermal throttle more often. You could go higher than 1050 likely, but personally for the most part due to the thermal throttling, I don't see a point. However, your cards may perform differently.

-I can offer no suggestions on voltage. It varies from card to card. My suggestion is to start at stock, and slowly decrease until you lose stability.

-Fans: The highest most comfortable setting you can place them on, and leave them there. Thermal throttling is an enemy of Vega.

It is recommended to use your manufacturer's default bios, but ensure it is up to date.

### Note 

This is experience with my personal vega cards. I have had users state that they ran vegas at stock settings, and had no personal issues. For me personally I seem to have issues leaving cards on stock, so I suggest these settings if you experience the same.

Also, sgminers and older miners can be problematic, but that is not just vega cards- That is all AMD cards. You may have to research and find known good settings, or adjust arguments in the command section of the miner.json by adding (changing if present) arguments.

Also on WINDOWS- I have had user reports of SWARM not reporting fan/temperature/power. SWARM uses a self-created application called odvii.exe, which uses C++ overdriveN/overdrive5 API's to gather gpu stats. OverdriveNtool does the same. If SWARM is reporting it cannot output fan/power/temps, try running OverdriveNtool in the build\apps folder. If it doesn't start, fails to query drivers- Then you either have a card 'soft' crashing from a miner/oc, or an issue with your driver.