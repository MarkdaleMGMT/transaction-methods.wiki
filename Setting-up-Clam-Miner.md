# Cloud CLAM Digger/Miner on Ubuntu

This wiki assumes that installation is done on Linux Distribution

## Install Dependencies

Update the dependencies:

```bash
apt-get --assume-yes update
apt-get --assume-yes upgrade
```

Install build requirements:
```bash
sudo apt-get --assume-yes install git build-essential libtool autotools-dev autoconf pkg-config libssl1.0-dev libboost-all-dev libkrb5-dev nodejs npm
```

CLAM (and bitcoin, and other cryptocurrencies) rely on [Berkeley DB 4.8](https://en.wikipedia.org/wiki/Berkeley_DB). Install it:
```bash
sudo add-apt-repository ppa:bitcoin/bitcoin -y
sudo apt-get --assume-yes update
sudo apt-get --assume-yes install libdb4.8-dev libdb4.8++-dev
```

## Install the CLAM client

Digital Ocean may require a temporary swap file for the current session. This will be cleared when the droplet is rebooted

You can skip this step if you're not on Digital Ocean

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Create a workspace folder to work out of:

```bash
cd ~
mkdir workspace
cd workspace
```

Clone the latest stable source code for the CLAM client:

```bash
git clone https://github.com/nochowderforyou/clams.git
```

Build the code:
```bash
cd clams
./autogen.sh
./configure
make
make install
```

Configure CLAM:

* Run `clamd` and take note of the password
* Run `sudo nano /root/.clam/clam.conf` and paste the following into the file (replacing the password and the email, as appropriate):

```bash
rpcuser=clamrpc
rpcpassword=<the password you copied earlier>
alertnotify=echo %s | mail -s "Clam Alert" <your email address>
```
* Make clam.conf owner-readable-only: `chmod 600 /root/.clam/clam.conf`

### Bootstrap the CLAM client

[@dooglus](https://bitcointalk.org/index.php?action=profile;u=3420) created [a bootstrap file](https://bitcointalk.org/index.php?topic=623147.msg9772191#msg9772191) that can be used to speed up the syncing process:

```bash
cd /root/.clam
wget https://s3.amazonaws.com/dooglus/bootstrap.dat
```


### Run The CLAM client

You're ready to go! Start the CLAM client in daemon mode by typing: `clamd`

I recommend running the client within a tmux session:
```bash
tmux
nohup clamd &
```

This way, if your SSH connection gets terminated, you can get back in with `tmux attach`

If you'd like to view the progress in another tmux pane:
* hit `ctrl+b` followed by  `%` (a percentage sign)
* enter `tail /root/.clam/debug.log`

#### Check that CLAM client is still running:

Not sure if `clamd` is still running? Type:
```bash
ps aux | grep clamd
```

You should see something like this:
```
root      6095 99.8 54.3 2091068 1111256 pts/3 SLl  Nov24 1270:34 clamd
root      8605  0.0  0.1  11748  2172 pts/0    S+   01:26   0:00 grep --color=auto clamd
```

You should see a line like the first one, with 'clamd' on the right end of the line. 

## Interacting with the CLAM daemon

Run `clamd help` to see a list of command available for use.

* `clamd getinfo` show basic info on your wallet (including total spendable balance)
* `clamd listaddressgroupings` - show all addresses with a balance
* `clamd sendtoaddress <recipient_address> <amount>` - send a certain amount of clam counts to a particular recipient
* `clamd getaddressesbyaccount ''` - list all your receiving accounts

Comments, criticism, feedback? Please let me know


## Configuring RPC Connection

1. Stop the clam daemon by typing the below command
```
clamd stop
```

2. Edit the configuration file 
```
nano ~/.clam/clam.conf
```

3. Paste the following configuration into the clam.conf and replace the **_<clam_rpc_user>_**, _**<clam_rpc_password>**_, _**<server_ip>**_ in the below configuration. Replace _**<connecting_ip>**_ with IP of server instance where the RPC client is running.

```
rpcuser=<clam_rpc_user>
rpcpassword=<clam_rpc_password>
alertnotify=echo %s | mail -s "Clam Alert" <alert email>

port=31174
rpcport=30174
daemon=1

rpcbind=127.0.0.1
rpcbind=<server_ip>

rpcallowip=127.0.0.1
rpcallowip=<connecting_ip>


```

4. Start the clam daemon
```
clamd
```

5. Allow port 31174 and 30174 on the firewall by entering the below commands
```
sudo ufw allow 30174/tcp
sudo ufw allow 31174/tcp
```
You can now connect to the clam miner via RPC