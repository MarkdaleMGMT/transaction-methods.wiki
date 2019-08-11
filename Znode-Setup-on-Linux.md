This post will walk you through the steps to get a znode up and running on a clean Linux instance. 

## 1. Secure Your Zcoin Wallet

### 1.1 Download and install the latest zcoin wallet from the following [Zcoin's Official Download Link](https://zcoin.io/get-zcoin/)

### 1.2 Encrypt your wallet if you have not already done so. 
Go to Settings > Encrypt Wallet. 
Keep your passphrase secure, you will need to for all future interactions with your Znode.

![image](https://user-images.githubusercontent.com/8964380/62817073-98d3fd00-bafe-11e9-887e-2e1f018df088.png)

### 1.3 Backup your wallet. 
Go to File > Backup Wallet. It is recommended to store this wallet on a separate physical drive or pen drive. 
The wallet.dat is encrypted so even if the wallet.dat is exposed, if your password is long enough, it will be secure.

## 2. Setup Funds for a Znode

On your local desktop wallet, click on Help > Debug Window and enter in the following commands.

### 2.1 Generate the Znode key. Copy the key to a separate notepad file.
```
znode genkey
```
### 2.2 Generate the znode deposit address. This generates the Znode Deposit Address for your 1000 XZC. Copy the address into a notepad file.
```
getaccountaddress ZN1
```

> If you have multiple znodes you can repeat steps 1 & 2, keeping in mind to increment the Znode Instance number _**ZN<Znode_Instance_No>**_

### 2.3 Send 1000 XZC in a single transaction to the deposit address noted in Step 2.2

Send EXACTLY 1000 XZC into the Znode Deposit Address that you just created in one single transaction. That means, don’t send 500 and then another 500! It has to be in one single transaction! Do not tick subtract fee from amount. 

It is not recommended to send it direct from an exchange as they might deduct certain withdrawal fees resulting in less than 1000 XZC in that transfer.

You will now need to wait for** 6 confirmations** for this transaction to be valid as your Znode deposit. We can proceed with the other steps in the meantime.

### 2.4 Lock the Zcoins allocated to the Znode

To do this, on your local desktop wallet turn on coin control by going to **Settings > Options > Wallet** and click on **Enable coin control features**. This will enable fine grained control of which funds you are using when making your next 1000 XZC deposit.

![image](https://user-images.githubusercontent.com/8964380/62817227-eb161d80-bb00-11e9-857a-d89a24a606c5.png)

Then go to your Send tab, and you will see Coin Control Features. Click on Inputs. You should see your 1000 XZC deposit there. Right click and click Lock Unspent. This means that when making your new deposit, your wallet will not touch these funds.

![image](https://user-images.githubusercontent.com/8964380/62817233-f5d0b280-bb00-11e9-954c-835644dcbf01.png)


Once you have done this, you can make the next 1000 XZC deposit for your next Znode. Repeat this everytime you have made a new Znode.

## 3. Configure your Znode on your desktop wallet

### 3.1 Get the transaction id and index of your Znode deposit

From your desktop wallet, go to Help > Debug Window and type:
```
znode outputs
```
You will receive an output similar to:
```
{ "d6fd38868bb8f9958e34d5155437d009b72dfd33fc28874c87fd42e51c0f74fdb" : "0", }
```
The key is your transaction id and the value is the index for your Znode deposit.  Note down these two values.

### 3.2 Create a configuration file in your zcoin wallet's data directory

Navigate to your wallet's data directory and create a **zcoin.conf** file

> On Windows this is located at %appdata%/zcoin (type this in Windows Explorer) unless you have changed the install directory.. In Mac, this is in your $HOME/Library/Application Support/zcoin/ and in Linux it’s typically in your $HOME/.zcoin folder.

### 3.3 Edit configuration to include Znode
Open **zcoin.conf** file to edit it and enter in the following format:
```
LABEL IP:8168 ZNODEPRIVKEY TXID INDEX​
```

* **LABEL**: Any name that you want to call your Znode in one word. For e.g. ZN1
* **IP**: Your Znode VPS IP and port (8168 for mainnet and 18168 for testnet)
* **ZNODEPRIVKEY**: This is the znode key that you obtained in **Step 2.1**
* **TXID**: This is the Transaction ID for the transaction in which you got your 1000 XZC deposited which you obtained in 
 **Step 3.1**
* **INDEX**: This is the Index of your transaction which you obtained in **Step 3.1**

Your config file should look similar to:
```
ZN1 51.52.53.54:8168 XrxSr3fXpX3dZcU7CoiFuFWqeHYw83r28btCFfIHqf6zkMp1PZ4 d6fd38868bb8f9958e34d5155437d009b72dfd33fc28874c87fd42e51c0f74fdb 0
ZN2 45.32.123.9:8168 7ER1fSLSDkmQmXX5i2rG7BUQFt8YeEfsNE6CDyjefFX2ZjgLEcJ ce4134046f75d9a7d0b2e86fb26e208095a9995eff5e169a4e2e047226120351 0
```

Save and close the config file.

### 3.4 Restart the wallet

## 4. Setup Znode On Linux 

### 4.1 Update the package repository

Enter the following commands. When asked to remove the installed libraries, select _**Keep the local version currently installed**_
```
sudo apt update
sudo apt upgrade
```

### 4.2 Setup Firewall

Enable the firewall. Enter **Y** to confirm when prompted
```
ufw enable
```

Allow firewall for certain ports by entering the commands below
```
ufw allow ssh/tcp
ufw limit ssh/tcp
ufw allow 8168/tcp
ufw allow 8888/tcp
ufw logging on
```
Port 8168 is required for your znode to communicate, whereas port 8888 is required to allow incoming RPC connections for znode running on mainnet.

### 4.3 Allocate a Swap File (Optional)

Only allocate a swap file if the server has less than 2GB of RAM, Follow the instructions from the following wiki: 

## 5. Installing ZNode

### 5.1 Download the latest zcoin linux package.

At the time of writing this wiki 0.13.8.3 was the most recent distribution. You will need to check and download the latest distribution 

```
cd ~
wget https://bitbucket.org/zcoinofficial/zcoin/downloads/zcoin-v0.13.8.3-linux64.tar.gz
tar xzvf zcoin-v0.13.8.3-linux64.tar.gz
```

### 5.2 Configuring ZNode

Create a config file, zcoin.conf:
```
mkdir ~/.zcoin
nano ~/.zcoin/zcoin.conf
```

Paste the following into the config file and replace the capitalized parameters. 
```
#----
rpcuser=ANYUSERNAME
rpcpassword=ANYPASSWORD
rpcallowip=127.0.0.1
rpcallowip=CONNECTINGIP
rpcbind=127.0.0.1
rpcbind=YOURZNODEIP
#----
listen=1
server=1
daemon=1
logtimestamps=1
txindex=1
#----
znode=1
externalip=YOURZNODEIP:8168
znodeprivkey=ZNODEPRIVKEY
```
* **CONNECTINGUP** : IP of the server connecting to Znode via RPC
* **ZNODEPRIVKEY** : ZNode's private key generated in **Step 2.1**
* **YOURZNODEIP** : IP of the server where the znode is installed

Save and close the file (Ctrl-X and Y).

### 5.3 Add zcoin-cli and zcoind to the PATH variable

Edit .bash_profile to update the PATH variable with zcoins binary files
```
nano ~/.bash_profile
```

Go to the end of the file (by pressing the down arrow) and paste the following line. Save and close file once done.
```
export PATH="$PATH:$HOME/zcoin-0.13.8/bin"
```

Load changes into the current session

```
source ~/.bash_profile
```

### 5.4 Start Zcoin Daemon

```
zcoind -daemon
```

The node will start syncing with the blockchain. This will take a while.

You can always check the status of syncing by typing and check how far the block number has gone in relation to our Block Explorer. 
```
zcoin-cli getinfo
```

## 6. Start your ZNode

From your wallet, go to your **Znodes** tab. If you have done it correctly, it should show your Znodes on the **My Znodes** tab. Click **Start-Missing** which starts all your Znodes that were listed in your _znode.conf_.

Your Znode should show **PRE_ENABLED** status now and after about 15 minutes or so, should transition to **ENABLED**. If it transitions to **EXPIRED**, there might be something wrong with your setup, double check again.

![image](https://user-images.githubusercontent.com/8964380/62840217-cb980580-bc64-11e9-859d-0e2c673a154f.png)


## 7. Getting your Znode Payments

Your first payment may take a week or more to show but afterwards should take place once every few days. As an estimate, _divide the total number of Znodes by 288_ and that will get you roughly the interval of your payouts in days. For example, there are 4,000 Znodes, the payout would be 4000/288 ≈ 14 days. The more Znodes there are, the longer the queue and wait between payouts.