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


https://bitcoin.org/en/full-node#other-linux-distributions