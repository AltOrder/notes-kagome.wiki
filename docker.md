# Kagome using Docker

Example for Kusama with Full syncing of an archive node.

```
docker pull kamilsa/kagome:affcdc0c
docker run -d \
  -p 30333:30333 -p 127.0.0.1:9933:9933 -p 127.0.0.1:9615:9615 \
  -v kagome:/kagome \
  kamilsa/kagome:affcdc0c \
  kagome \
  --chain kusama \
  --base-path kusama-node \
  --rpc-host 0.0.0.0 --rpc-port 9933 --rpc-method unsafe \
  --no-mdns \
  --sync Full \
  --name KagomeNode \
  --prometheus-host 0.0.0.0 --prometheus-port 9615  \
  --telemetry-url 'wss://telemetry.polkadot.io/submit 1' \
  --listen-addr '/ip4/0.0.0.0/tcp/30333' \
  --public-addr '/ip4/111.111.111.111/tcp/30333'
```

## Things to change
- **Important**: Change ``111.111.111.111`` to your public ip.
- Change the name ``KagomeNode`` to your telemetry name.
- Ports are standard (30333, 9933, 9615).
- Telemetry only to polkadot.io, not 1kv since we are not production ready.
- Syncing is Full which proceeds from first to last block. This can be changed to Fast to get to the tip of the chain faster followed by a backfill. 

## Remarks
- July 17: the standard docker images ``soramitsu/kagome:latest`` have a [bug](https://github.com/soramitsu/kagome/issues/1694) that does not allow to restart ``kagome``. This is due to as of yet not working pruning code.
- The docker image ``kamilsa/kagome:affcdc0c`` from one of Kagome's lead developers has no pruning and ~~works for archive mode~~. 
- July 31: The docker image ``kamilsa/kagome:affcdc0c`` fails at #8138862. See [bug](https://github.com/soramitsu/kagome/issues/1714). Snapshot is available [here](snapshots).
- You need a lot of disk space: 2 TB.
- Syncing is slow (several days, possibly weeks).
- The Fast syncing nodes crashes regularly, but can resume on restart.