# Allocating a Swap File

Allocating a swap file can guard your VPS server against out of memory errors in the event your RAM is fully utilized. This step is optional if your VPS / remote server has a lot of RAM. It is generally not needed if you have 2 gb of RAM or more. It may work with 1 gb of RAM as well.

Swap is an area on a hard drive that has been designated as a place where the operating system can temporarily store data that it can no longer hold in RAM. Basically, this gives you the ability to increase the amount of information that your server can keep in its working “memory”, with some caveats. The swap space on the hard drive will be used mainly when there is no longer sufficient space in RAM to hold in-use application data.

The information written to disk will be significantly slower than information kept in RAM, but the operating system will prefer to keep running application data in memory and use swap for the older data. Overall, having swap space as a fall back for when your system’s RAM is depleted can be a good safety net against out-of-memory exceptions on systems.

### 1. Create a file which will be used for swap.
The command below allocates a file of 4GB in size
 
```
fallocate -l 4G /swapfile
```

### 2. Grant root user read & write access to the swap file
```
chmod 600 /swapfile
```

### 3. Set up a Linux swap area

Use the `mkswap` utility to set up the file as Linux swap area:

```
mkswap /swapfile
```

### 4. Enable the swap

Activate the swap file with the following command

```
swapon /swapfile
```

### 5. Make swap file allocation permanent
To make the change permanent you will need to edit the /etc/fstab file as follows:

a.  Edit the /etc/fstab file

```
nano /etc/fstab
```

b. Append the following line to the file (press tab to separate each word/number ). Save and close the file

```
/swapfile none swap sw 0 0
```

### 6. Reboot the server

```
reboot now
```

## References
* [Create a Linux Swap File](https://linuxize.com/post/create-a-linux-swap-file/)
* [Zcoin's Znode Setup Guide](https://zcoin.io/zcoin-znode-setup-guide/)