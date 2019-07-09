#Zcoin Wallet Setup on Linux 

For the zcoin wallet to be used on a Linux server we need a graphical user interface. A new Linux instance does not come up with GUI setup with default. Therefore, this guide will first help you download and setup the wallet, followed up by the setting up a GUI on Linux

## Setup a Swap File

The build process consumes a lot of RAM, as a safeguard we will extend the RAM to a swap file. Follow the steps from the following wiki to allocate a swap file: [Allocating a Swap File](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Allocating-a-Swap-File) 

## Install Zcoin Wallet

### 1. Install Dependencies

#### 1.1 Update packages
```
sudo apt-get update
```

#### 1.2 Install required packages

```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-all-dev
```

#### 1.3 Install Berkeley DB 4.8

```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```

#### 1.4 Install QT 5

```
sudo apt-get install libminiupnpc-dev libzmq3-dev
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
```

### 2. Build

#### 2.1 Clone the source

```
git clone https://github.com/zcoinofficial/zcoin
```

#### 2.2 Build Zcoin-core

Configure and build the headless Zcoin binaries as well as the GUI 

```
./autogen.sh
./configure
make
```
#### 2.3 Verify if the source has been built correctly. The below command will run unit tests

```
make check
```

## Setup a GUI on Instance 

To setup a GUI on a linux instance follow the steps 1-4 in the following guide: [Setup  GUI](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setting-up-VNC-on-Linux-Instance)

## Access Linux GUI through VNC Viewer

To access the Linux GUI through a VNC Viewer follow step 5 in the following guide: [Access Linux Desktop](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setting-up-VNC-on-Linux-Instance#5-connecting-to-a-remote-desktop)

## Run Zcoin Wallet 

Through VNC Viewer, from **Applications** open **Terminal Emulator**

![image](https://user-images.githubusercontent.com/8964380/60921735-3bcbf980-a269-11e9-81cd-e089ae42cf5a.png)

Enter the following commands

```
cd zcoin/src/qt
./zcoin-qt
```

This will open up the zcoin wallet on your Desktop, as show in the screenshot below 
![image](https://user-images.githubusercontent.com/8964380/60921932-a2e9ae00-a269-11e9-9e15-6116cde603c8.png)