This guide assumes that you are Linux Instance runs Ubuntu 18.04

## 1. Installing Desktop Environment and VNC Server

### 1.1 Update your list of packages

Update your packages using the below command. Note, if you have already done so earlier, you may skip this step.
```
sudo apt update
```
### 1.2 Install the Xfce desktop environment

```
sudo apt install xfce4 xfce4-goodies
```

### 1.3 Install TightVNCServer 

```
sudo apt install tightvncserver
```

This will enable you to interact with the desktop environment remotely. The linux server will run the VNC server, while your own personal desktop will run a VNC client to connect remotely.

## 2. Setup VNC Server
### 2.1 Start VNC Server

Use the `vncserver` command to set up a secure password and create the initial configuration files:

```
vncserver
```
You'll be prompted to enter and verify a password to access your machine remotely. Note down the password:

```
Output
You will require a password to access your desktops.

Password:
Verify:
```

The password must be between six and eight characters long. Passwords more than 8 characters will be truncated automatically.

Once you verify the password, you'll have the option to create a a view-only password, Type N and hit Enter. The process then creates the necessary default configuration files and connection information for the server.

### 2.2 Configure VNC Server

The VNC server needs to know which commands to execute when it starts up. Specifically, VNC needs to know which graphical desktop it should connect to.

These commands are located in a configuration file called xstartup in the .vnc folder under your home directory. The startup script was created when you ran the vncserver in the previous step, but we'll create our own to launch the Xfce desktop.

When VNC is first set up, it launches a default server instance on port 5901. This port is called a display port, and is referred to by VNC as :1. VNC can launch multiple instances on other display ports, like :2, :3, and so on.

Because we are going to be changing how the VNC server is configured, 

#### 2.2.1 Stop the VNC server

Stop VNC server instance that is running on port 5901 with the following command:

```
vncserver -kill :1
```

The output should look like this, although you'll see a different PID:
```
Output
Killing Xtightvnc process ID 17648
```

#### 2.2.2 Backup the original xstartup file

```
mv ~/.vnc/xstartup ~/.vnc/xstartup.bak
```

#### 2.2.3 Modify configuration

Now create a new xstartup file and open it in your text editor:

```
nano ~/.vnc/xstartup
```

Commands in this file are executed automatically whenever you start or restart the VNC server. We need VNC to start our desktop environment if it's not already started. Add these commands to the file:

```
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```

The first command in the file, xrdb $HOME/.Xresources, tells VNC's GUI framework to read the server user's .Xresources file. .Xresources is where a user can make changes to certain settings of the graphical desktop, like terminal colors, cursor themes, and font rendering. The second command tells the server to launch Xfce, which is where you will find all of the graphical software that you need to comfortably manage your server.

To ensure that the VNC server will be able to use this new startup file properly, we'll need to make it executable.

```
sudo chmod +x ~/.vnc/xstartup
```

Now, restart the VNC server.

```
vncserver
```

You'll see output similar to this:
```
Output
New 'X' desktop is your_hostname:1

Starting applications specified in /home/root/.vnc/xstartup
Log file is /home/root/.vnc/your_hostname:1.log
```

