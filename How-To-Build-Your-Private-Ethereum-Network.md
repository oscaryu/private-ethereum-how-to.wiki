## Private Ethereum Network

This is a guide for starting your own custom Ethereum blockchain on Linux, not to be confused with starting a node on the main Ethereum blockchain. Here we are starting an entirely new and separate blockchain that cannot interact with Ethereum mainnet.

## Prerequisites
1. Linux servers with root or sudo access
1. geth installed


## Linux
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html

## geth

```
 sudo apt-get install software-properties-common
 sudo add-apt-repository -y ppa:ethereum/ethereum
 sudo apt-get update
 sudo apt-get install ethereum
```


## genesis file

```
{
   "config": {
      "chainId": 12345,
      "homesteadBlock": 0,
      "eip155Block": 0,
      "eip158Block": 0,
      "byzantiumBlock": 0
   },
   "difficulty": "400",
   "gasLimit": "2000000",
   "alloc": {}
}

geth --datadir ./eth/data init genesis.json
```

## node(s)

```
/usr/bin/geth --verbosity 6 --datadir /opt/eth/data --networkid 12345 --port 30302 --rpc --rpcaddr 127.0.0.179 --rpcport 8545 --rpcapi web3,eth --rpccorsdomain http://www.yourdomain.com --bootnodes enode://3626da94b109103b683209c4272f085a285e3dac9fc152d3a6486e5619c112dacd5de2fd5d9b5b89f4deb3ed9b8e65b9c6c3b87d798af297d0880caf41fe384a@127.0.0.12:30301,enode://c943eff62d7ccf20c62cb5b2f8b5f79b9a873976fc70aabfc4a3e89c3e99933fca520cb41816f4f4f38f450a72f0fcb535c7241eaf1ecf8c37e1cb2b41fc2e1c@127.0.0.179:30302,enode://5c077498a6da3914983ca70f7a2671492a127f7d57d546efcbdb6031e226c2fa32ddd32b93bc17557c875861010121b7a51f22b8a79e7128dcbbbfb347a5ddbb@127.0.0.120:30303 –mine

sudo geth attach ipc:/opt/eth/data/geth.ipc
```

## explorer

`https://github.com/carsenk/explorer`

## stats

```
https://github.com/ethereum/go-ethereum/wiki/Setting-up-monitoring-on-local-cluster
https://github.com/cubedro/eth-netstats
https://github.com/cubedro/eth-net-intelligence-api
```
