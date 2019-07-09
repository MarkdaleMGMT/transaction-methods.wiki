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

## 3. Running VNC as a System Service

This section will run VNC as a daemon

### 3.1 Configure VNC Service

First, create a new unit file called /etc/systemd/system/vncserver@.service using your favorite text editor:

```
sudo nano /etc/systemd/system/vncserver@.service
```

Paste the following lines to the file:

```
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=root
Group=root
WorkingDirectory=/root

PIDFile=/root/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x800 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

Save and close the file.

### 3.2 Reload the new configuration

Next, make the system aware of the new unit file.

```
sudo systemctl daemon-reload
```

Enable the unit file.

```
sudo systemctl enable vncserver@1.service
```

### 3.3 Restart the VNC Service

Stop the current instance of the VNC server if it's still running.

```
vncserver -kill :1
```

Then start vncserver systemd service.

```
sudo systemctl start vncserver@1
```

You can verify that it started with this command
```
sudo systemctl status vncserver@1
```

If it started correctly, the output should look like this:

```
● vncserver@1.service - Start TightVNC server at startup
   Loaded: loaded (/etc/systemd/system/vncserver@.service; indirect; vendor preset: enabled)
   Active: active (running) since Mon 2019-07-08 04:25:31 UTC; 1 day 14h ago
 Main PID: 18817 (Xtightvnc)
    Tasks: 82 (limit: 1152)
   CGroup: /system.slice/system-vncserver.slice/vncserver@1.service
           ├─18817 Xtightvnc :1 -desktop X -auth /root/.Xauthority -geometry 1280x800 -depth 24 -rfbwait 120000 -rfbauth /root/.vnc/passwd -rfbport 5901 -fp /usr/share/fonts/X11/misc/,/usr/
           ├─18823 /bin/sh /etc/xdg/xfce4/xinitrc -- /etc/X11/xinit/xserverrc
           ├─18833 xfce4-session
           ├─18836 /usr/bin/dbus-launch --sh-syntax --exit-with-session xfce4-session
           ├─18837 /usr/bin/dbus-daemon --syslog --fork --print-pid 5 --print-address 7 --session
           ├─18841 /usr/lib/x86_64-linux-gnu/xfce4/xfconf/xfconfd
           ├─18845 /usr/bin/ssh-agent -s
           ├─18849 xfwm4
           ├─18853 xfce4-panel
           ├─18855 Thunar --daemon
           ├─18857 xfdesktop
           ├─18861 xfsettingsd
           ├─18874 xfce4-power-manager
           ├─18878 /usr/lib/at-spi2-core/at-spi-bus-launcher
           ├─18881 /usr/lib/gvfs/gvfsd
           ├─18887 /usr/bin/dbus-daemon --config-file=/usr/share/defaults/at-spi2/accessibility.conf --nofork --print-address 3
           ├─18898 /usr/lib/at-spi2-core/at-spi2-registryd --use-gnome-session
           ├─18901 /usr/lib/x86_64-linux-gnu/xfce4/notifyd/xfce4-notifyd
           ├─18905 /usr/lib/x86_64-linux-gnu/xfce4/panel/wrapper-1.0 /usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libsystray.so 6 20971571 systray Notification Area Area where notification
           ├─18906 /usr/lib/x86_64-linux-gnu/xfce4/panel/wrapper-1.0 /usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libactions.so 2 20971572 actions Action Buttons Log out, lock or other sys
           ├─18913 /usr/lib/gvfs/gvfs-udisks2-volume-monitor
           ├─18920 /usr/lib/gvfs/gvfsd-trash --spawner :1.13 /org/gtk/gvfs/exec_spaw/0
           ├─18927 /usr/lib/gvfs/gvfsd-metadata
           ├─18952 /usr/lib/gnome-terminal/gnome-terminal-server
           ├─18958 /usr/lib/dconf/dconf-service
           ├─18964 sh
           ├─19134 ./zcoin-qt
           ├─19179 sh
           └─19182 xfce4-notes
```

Your VNC server will now be available when you reboot the machine.




## 4. Setting up VNC Remote Desktop Client

This setup only needs to be done once.

### 4.1 Download and Install PuTTY

Download and install PuTTY from the following link https://www.putty.org/

### 4.2 Download and Install VNC Viewer

Download and install VNC Viewer from the following link https://www.realvnc.com/en/connect/download/viewer/


## 5. Connecting to a Remote Desktop 

Steps 5.1 and 5.2 only need to be done once

### 5.1 Configure Tunnel on PuTTY

Enter the IP address under **Host Name** field and name of the server **Saved Sessions** field. Click on the **Save** button
![image](https://user-images.githubusercontent.com/8964380/60919890-de35ae00-a264-11e9-901b-d4fbb8a9d1d0.png)

On the side menu, go to Connection -> SSH -> Tunnels
![image](https://user-images.githubusercontent.com/8964380/60920078-52705180-a265-11e9-9a35-2cbdf559cd4d.png)

In the **Source port** field enter 5901, and 127.0.0.1:5901 in the **Destination** field. Then click Add.

![image](https://user-images.githubusercontent.com/8964380/60920251-beeb5080-a265-11e9-9001-bb347d44dfee.png)

![image](https://user-images.githubusercontent.com/8964380/60920283-d1658a00-a265-11e9-8c34-1d33f615813a.png)

Navigate back to **Session** option from the side menu and click Save


### 5.2 Setup a  VNC Viewer Session 

Open VNC Viewer. From the **File** Menu, click on **New Connection**

![image](https://user-images.githubusercontent.com/8964380/60920992-80ef2c00-a267-11e9-8021-9cdd410341a7.png)

Enter localhost:5901 under the VNC Server field name
![image](https://user-images.githubusercontent.com/8964380/60921073-ab40e980-a267-11e9-8822-44b335bc3645.png)

Click OK. Your connection is now setup.

![image](https://user-images.githubusercontent.com/8964380/60921151-d4617a00-a267-11e9-81ed-00211bf75635.png)

### 5.3 Open an SSH connection to the server

Open PuTTY and load the session created in Step 5.1. This will also create a tunnel through port 5901 of your desktop to 5901 of server (port which VNC server is listening for connections on), and therefore allow a remote desktop connection.

### 5.4 Open an Remote Desktop session to the server via VNC Viewer
Double click on the newly created connection on VNC Viewer. You will have to enter the VNC password setup in Step 2.1.
If logged in successfully, you should see a desktop environment similar to the one below.

![image](https://user-images.githubusercontent.com/8964380/60921285-20142380-a268-11e9-802a-cc9653871303.png)

