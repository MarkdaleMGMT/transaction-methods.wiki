## Dependencies

Running the project requires node, npm and git to be installed on the server. If you already have these packages installed, you may skip this section. 

Login to the server via ssh if you're not already logged in. See [Connecting to a remote instance.](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Connecting-to-a-remote-instance)

1. Stage updates by entering the command in your terminal:
```
apt-get update
```

2. Install node, npm, and git. Enter 'Y' to continue with installation.

```
apt-get install nodejs npm git
```

3. Confirm installation by entering the following commands:

```
node -v
npm -v
git --version
```

Sample output:

```
root@phpmyadmin-ayesha:~# node -v
v8.10.0
root@phpmyadmin-ayesha:~# npm -v
3.5.2
root@phpmyadmin-ayesha:~# git --version
git version 2.17.1
```

4. Install pm2, a process management tool for node.

```
npm install pm2@latest -g
```

5. Verify the installation once again

```text
pm2 --version
```

Sample Output:

```text
root@phpmyadmin-ayesha:~# pm2 --version
3.2.3
```

All the required dependencies/packages should be installed on your instance.

Step 3: [Setup core back end and front end server](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setup-core-back-end-and-front-end-servers)