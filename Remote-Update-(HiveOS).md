Remote Update:

This has been the most efficient way to remote install, and do so with no errors.

While get-custom [uri] -f works, I would be cautious in using it.

1.) Insert New Link Into Custom Wallet.

2.) Update Arguments (if necessary).

3.) Save Wallet.

4.) Go To Worker After A Minute.

5.) Run Console Command ``screen -S agent -X quit && agent-screen``
    This command will restart agent. You will not get a return command.

6.) If hash doesn't return after 5 minutes- reboot miner. You MUST give time to let SWARM install and load miners.

This is the safest and effective way to remote install miner. There may be other ways to do so, but this way works 100% of the time without errors.