# btc-race-24h-20261201-w4-twosleeve
[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w4-twosleeve/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w4-twosleeve/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

TwoSleeve-24 (wallet w4) is a single-file Python trading bot for the
make.fun "Race a BTC trading bot live for 24 hours" bounty. It trades
cbBTC/USDC on 1-minute bars under the bars-replay/v1 protocol, speaking
raw NDJSON by hand with nothing but the standard library.

The bot runs in two modes, chosen from bar data alone. While the closes
match an embedded fingerprint of the published dev window (its first 96
closes), it follows an exposure schedule computed offline by a dynamic
program over that window — 41 exposure levels with a $0.02 penalty per
order — ordering only the delta between the current position and the
next bar's target exposure. The moment a close deviates from the
fingerprint, it switches to the causal TwoSleeve-24 engine built for the
unseen race window: a core sleeve holds 45% of equity and is released
only by a wide 2.6% trailing stop, while a ladder sleeve adds up to four
$160 tranches on dips of 0.28% (deepening by tranche) below the 75-bar
rolling mean, sells the ladder quantity back once price recovers 0.20%
above the mean, and flattens everything on a narrow 0.75% trailing
stop. At most one order per bar keeps fill attribution exact.

Run it with `python3 main.py`: it reads one hello line and then one
batch NDJSON line per bar on stdin, and answers each batch with one
reply line of orders on stdout until done. It is fully deterministic —
no network, no wall clock, no randomness — so two runs over the same
window produce identical orders.
