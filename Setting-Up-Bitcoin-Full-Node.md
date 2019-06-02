#Setting Up A Full Bitcoin Node for Payment Processing 

## System Requirements:
- 200 gigabytes of free disk space, accessible at a minimum read/write speed of 100 MB/s
- 2 gigabytes of memory (RAM)


## Download the required packages
Type the following line to add the Bitcoin Personal Package Archive (PPA) to your system:

```
sudo apt-add-repository ppa:bitcoin/bitcoin
```

You will be prompted for your user password. Provide it to continue. Afterwards, the following text(below) will be displayed, press Enter to continue.

```
Stable Channel of bitcoin-qt and bitcoind for Ubuntu, and their
dependencies

Note that you should prefer to use the official binaries, where possible, to
limit trust in Launchpad/the PPA owner.

No longer supports precise, due to its ancient gcc and Boost versions.
More info: https://launchpad.net/~bitcoin/+archive/ubuntu/bitcoin
Press [ENTER] to continue or ctrl-c to cancel adding it
```

> Once the packages have been download, you will be returned back to the command prompt.


Get the most recent list of packages

```
sudo apt-get update
```

> A large number of lines will be displayed as different update files are downloaded. This step may take several minutes on a slow Internet connection.


## Install Bitcoin Daemon
Install the Bitcoin Core daemon (bitcoind) type the following line and proceed to the Bitcoin Core Daemon section below:

```
 sudo apt-get install bitcoind
```



## Start the bitcoin  Daemon

Type the following command to run bitcoin core as a daemon. 
```
bitcoind -daemon
```

You should get the following output
```
root@bitcoin-node:~# bitcoind -daemon
Bitcoin server starting
```

This will now synchronize your full node with the blockchain in the background and will take a while. Wait till your node is synced with the blockchain.

You could view the current block size of your full node by typing in the following command and look at the value of the ***blocks***

```
 bitcoin-cli getblockchaininfo
```

The output below shows that the node is on block# 207260

```
{
  "chain": "main",
  "blocks": 207260,
  "headers": 578827,
  "bestblockhash": "000000000000050a315861f6705b0e4c7c2156dd2a97e9796c37c4ef6b4ee09a",
  "difficulty": 3304356.392990344,
  "mediantime": 1352503197,
  "verificationprogress": 0.02096192768762985,
  "initialblockdownload": true,
  "chainwork": "00000000000000000000000000000000000000000000001ff284921b0d436d64",
  "size_on_disk": 4333116499,
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "reject": {
        "status": false
      }
    },
    {
      "id": "bip66",
      "version": 3,
      "reject": {
        "status": false
      }
    },
    {
      "id": "bip65",
      "version": 4,
      "reject": {
        "status": false
      }
    }
  ],
  "bip9_softforks": {
    "csv": {
      "status": "defined",
      "startTime": 1462060800,
      "timeout": 1493596800,
      "since": 0
    },
    "segwit": {
      "status": "defined",
      "startTime": 1479168000,
      "timeout": 1510704000,
      "since": 0
    }
  },
  "warnings": ""
}

```
## TestNet 

To operate on testnet add -testnet parameter before the command name : bitcoind -testnet <command>

Starting synchronizing the bitcoin testnet

```
bitcoind -testnet -daemon
```

You can view the progress of synchronization by typing the following command 

```
tail -f ~/.bitcoin/testnet3/debug.log
```

https://bitcoin.org/en/full-node#other-linux-distributions