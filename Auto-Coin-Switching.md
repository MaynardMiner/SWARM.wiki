Auto-Coin Switching

SWARM has the capability to choose the most profitable coin for each algorithm, allowing you to pinpoint your miner for 'coin pumps' and getting extra share percentage. As far as which version is better: Auto_Coin vs Auto_Algorithm - It really varies on the trading day.

The principle design behind this SWARM was to offer users the ability to mine by the most immediate pricing data possible. API/Status, while is effective in determining algorithm data, along with yiimp internal stratum switching: The drawback is the fact that yiimp calculates profit based on 5 minute historical shares and difficulty. Meanwhile, the api/currencies data is much closer to relative market pricing, but is volatile in nature, and changes frequently.

So depending on market conditions, both have advantages and disadvantages.

I intend to write a future wiki article regarding the math behind yiimp pool api/status calculations, and why it led to the creation of auto-coin, along with posting code from yiimp and SWARM detailing the thought process behind SWARM's auto-coin design. But for now, join the discord in README to see the discussion of differences between using api/currencies and api/status, and the operation of my miner. I also am limited about sharing my premises, as I wish to protect the efforts into SWARM's design.

Setting Coin Switching

To coin switch, you must do the following:

1.) -Auto_Coin must be set to "Yes" 2.) You must specify a coin pool (see coinpools folder for their names) in -Poolname argument. 3.) Optional: Coin Pools have the ability to specify a specified coin, such as GIN or RVN. Utilizing the -(coinpool)_Wallet1 and -(coinpool)_Password1 arguments will allow to exchange into a coin your pool can exchange into.

Coin-Switching has two modes:

-Favor_Coins "Yes"

This is the default mode for coin-switching. SWARM removes the most profitable algorithms from the final profit calculation when the most profitable algorithm is from a coinpool. This means when mining from a coinpool, you will only mine coins.

-Favor_Coins "No"

This mode continues to factor algorithms into the final profit calculation. This means that when the most profitable algorithm is from a coinpool, it will find the most profitable selection between the algorithm/coin.

Note

If you do not wish to utilize the coin profit switching feature of SWARM- Setting -Auto_Coin "No" will turn MM.Hash into a legacy-mode script miner, allowing you to mine only by the algorithm.
