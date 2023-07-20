# Notes for Kagome

Notes on how to run a [Kagome](https://github.com/soramitsu/kagome) client as validator for Kusama and Polkadot.

## Warning

Kagome is a cutting edge client for polkadot. Compared to the Parity client, used by >99% of validators, the risk of failure is probably much higher. However, at AltOrderCap we enjoy to be contrarian and prefer alternative strategies. Having multiple client implementations is also good for the polkadot network since it promotes decentralization.

For testing, we intend to run the Kagome client for our AltOrderCap/Bis node on Kusama: [G1dK9mW88ubm2MB6mqLNy7mKt7jrqzzDpWf5DsjCryKVqJs](https://kusama.subscan.io/account/G1dK9mW88ubm2MB6mqLNy7mKt7jrqzzDpWf5DsjCryKVqJs). If you feel adventereous and help us with this experiment, you can [nominate us](https://polkadot.js.org/apps/#/staking/targets?rpc=wss%3A%2F%2Fksm-rpc.stakeworld.io&filter=AltOrderCap). Chaos promised!

## Deploy using Docker

Seems stable as of July 20 and easy. However, *block pruning is not working* and *it is not tested as active validator*. Details are [here](wiki/docker).

## Deploy using compiled binaries

Complicated and time-consuming. We did not manage to have a stable deployment yet. Details are [here](wiki/compile).

## Feedback

Open an issue for this repo or via @alt.order:matrix.org for Matrix chat.