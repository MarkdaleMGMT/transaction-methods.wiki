## 1. Backup your wallet

SSH in to your ZNode and download. Navigate to the zcoin directory and make a copy of the wallet.dat backup file 
```
cd ~/.zcoin
cp wallet.dat ~/wallet_bkp.dat
```

## 2. Get the status of the node

```
zcoin-cli znsync status
```
You should get an output similiar to the one below:

```
{
  "AssetID": 999,
  "AssetName": "ZNODE_SYNC_FINISHED",
  "Attempt": 0,
  "IsBlockchainSynced": true,
  "IsZnodeListSynced": true,
  "IsWinnersListSynced": true,
  "IsSynced": true,
  "IsFailed": false
}

```

If **IsFailed** is _true_ **IsBlockchainSynced** is _false_ we will need to identify the block number where the syncing stopped. Use the following command to do that:

```
zcoin-cli getinfo
``` 
The output should look similar to this:

```
{
  "version": 130810,
  "protocolversion": 90026,
  "walletversion": 130000,
  "balance": 0.00000000,
  "blocks": 235203,
  "timeoffset": 0,
  "connections": 3,
  "proxy": "",
  "difficulty": 7320.564113927287,
  "testnet": false,
  "keypoololdest": 1565407446,
  "keypoolsize": 100,
  "paytxfee": 0.00000000,
  "mininput": 0.00001000,
  "relayfee": 0.00001000,
  "errors": ""
}

```

Extract the **blocks** attribute and find the associated hash using any zcoin [block explorer](https://explorer.zcoin.io/).
For example in this case the **hash** for **block 235203** is `11287adf0f7c2b8e954821dd3644d81126597d4842ff5d57fa13e74aa46b70f6 `. We will need this later.

## 2. Mark the block invalid

With the block hash above, the reconsiderblock command is used. Example:

```
zcoin-cli reconsiderblock 11287adf0f7c2b8e954821dd3644d81126597d4842ff5d57fa13e74aa46b70f6 
```


## 3. Stop the znode daemon

```
zcoin-cli stop
```

## 3. Delete cached data

Delete zncache.dat and znpayments.dat that are located in the Zcoin home directory.

```
 rm -v ~/.zcoin/zncache.dat
 rm -v ~/.zcoin/znpayments.dat
```

## 4. Upgrade Znode to the latest binary

### 4.1 Download the latest binaries 

Download the latest binary into your home directory by entering the following commands

**Note:** You can get the link to the latest binary from https://github.com/zcoinofficial/zcoin/releases.
At the time of writing this tutorial, the latest version was 0.13.8.10. Make sure to replace the link with that of the latest binary

```
cd ~
wget https://github.com/zcoinofficial/zcoin/releases/download/v0.13.8.10/zcoin-0.13.8.10-linux64.tar.gz
```

### 4.2 Delete the old binaries 

List the downloaded znode versions
```
cd ~
ls
```

In the example below, we are upgrading from 0.13.5 to 0.13.6. Take note of the versions of the previously installed and latest binary
```
zcoin-0.13.6.2-linux64.tar.gz  zcoin-0.13.5    zcoin-v0.13.5.1-linux64.tar.gz 
```

Delete the old binaries. Change the version number in the command below

```
cd ~
rm -rv zcoin-0.13.5
```

### 4.3 Unpack the downloaded binaries

```
cd ~
tar xvzf zcoin-0.13.6.2-linux64.tar.gz
```

### 4.4 Update the environment variable with new binary

Edit .bash_profile to update the PATH variable with zcoins binary files

```
nano ~/.bash_profile
```

Update the line where zcoin binaries are added to the PATH variable

Before updating the file looks like:
```
export PATH="$PATH:$HOME/zcoin-0.13.5/bin"
```

After editing the same line should look like:
```
export PATH="$PATH:$HOME/zcoin-0.13.6/bin"
```

Load changes into the current session

```
source ~/.bash_profile
```

## 5. Start Zcoin Daemon

Start zcoind again. 
```
zcoind -daemon
```

The node will start syncing with the blockchain. This will take a while.

You can always check the status of syncing by typing and check how far the block number has gone in relation to our Block Explorer.

```
zcoin-cli getinfo
```

## 6. Start your ZNode
From your wallet, go to **My Znodes** tab. Right click the node which you upgraded and click **Start Alias**. Enter the pass phrase and confirm.

