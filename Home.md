Welcome to the mev-mantis wiki!

# An introduction to MEV on Ethereum

## What is MEV?
[i'M NeW tO mEv.](https://mteam88.github.io/posts/im-new-to-mev/#i-want-to-make-an-mev-bot-where-do-i-start)

**Humans seek value,** **to store and to exchange as well as to extract**. Dealt with the problem of finding a coincidence of wants. Invented hard money and later fiat currency. Capital emerged. “Capital markets scaled… arbitragers were born.”

**🔗**[Ethereum is a dark forest.](https://www.paradigm.xyz/2020/08/ethereum-is-a-dark-forest)

“The [mempool](https://ethereum.org/en/developers/docs/transactions/#transaction-lifecycle) sets the stage for an adversarial game, MEV, played by **rational** economic actors.”

MEV is the value that can captured on-chain from block production: ordering:.

censoring: **🔗**[How the winner got Fomo3D prize — A detailed explanation.](https://medium.com/coinmonks/how-the-winner-got-fomo3d-prize-a-detailed-explanation-b30a69b7813f)

and/or inserting transactions:.

“[SUAVE is Flashbots’](https://writings.flashbots.net/the-future-of-mev-is-suave) announced project which aims to decentralize the block building process.”

## Incentives:

Writers claim actors motivations forms a [Schelling point](https://en.wikipedia.org/wiki/Focal_point_(game_theory)). 

each party had its own incentives.

Users: who prefer to get their transactions included in a block 
paid a gas fee.

Wallets: who wished to acquire more users 
provided the lowest latency.

Mining pools were incentivized to include transactions paying the highest fees.

Miners: were incentivized to compete for the Coinbase reward 
received for mining a valid block.

**🔗**[Episode 216: A Dip into the mempool & MEV with Project Blanc](https://www.youtube.com/watch?v=gi6MU6Xcmok&t=1008s)

Capital: started with a small round (pretty much all you need is the cost of the transaction), most strategies relies on flashloans.

strategies: mentioned sandwiching the sandwicher. How far can we go doing that?

![image](https://github.com/Amenokal-Labs/mev-mantis/assets/128217762/b863cfde-cd87-4c73-9a5e-111ab1ccdd63)

## Types of MEV:

### Arbitrage:

**🔗**[Why is arbitrage trading legal?](https://www.investopedia.com/articles/investing/032615/why-arbitrage-trading-legal.asp)

Occurs when price discrepancies of an asset exist in different markets.

Contributing towards [market efficiency](https://www.investopedia.com/terms/m/marketefficiency.asp).

Most frequent form. (Too crowded)

Keeps prices inline with competing AMMs and off-chain oracle prices.

**🔗**[Another thing to avoid.](https://discord.com/channels/755466764501909692/795777653197635596/1120172766075818057)

### Liquidations:

Occurs when a debt position on-chain becomes undercollateralized.

**🔗**[Creating a liquidation script for AAVE.](https://medium.com/coinmonks/creating-a-liquidation-script-for-aave-defi-protocol-ef584ad87e8f)

**🔗**[strategies](https://www.mev.wiki/attack-examples/liquidations): (open sourced strategies are most likely unprofitable)

### Sandwiches:

Occurs when a user sends a swap transaction to the general memory pool with a non-zero slippage.

Most well known (user facing).

1) user sends a swap transaction to mempool with a non-zero slippage

2) bot front run the user by placing a transaction in front of the user’s transaction to get a better [fill](https://www.investopedia.com/terms/f/fill.asp).

3) fill the user at their max slippage tolerance by moving the price before their trade is executed.

4) place a transaction behind the user known as back running to capture the profit of the price being bid up.

### Long-tail:

Opportunities relies here. Need to explore further.


# Golang references:
[Ethereum Development with Go.](https://goethereumbook.org/en/)

`getEtherscanKey()`:

[A no-nonsense guide to environment variables in Go.](https://levelup.gitconnected.com/a-no-nonsense-guide-to-environment-variables-in-go-55d7661f09b0)


`getBalance()`:

[Consuming a RESTful API with Go.](https://tutorialedge.net/golang/consuming-restful-api-with-go/)

`getBalances()`:

[Pass variable number of arguments to a function in Golang.](https://golangbyexample.com/go-variadic-function/)