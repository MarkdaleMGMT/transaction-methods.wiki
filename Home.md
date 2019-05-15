This wiki is the main source for developers contributing to/ working with the project

# Project Architecture
![image](https://user-images.githubusercontent.com/8964380/52172435-f7c64d00-273c-11e9-8337-a92495ad6b07.png)


The application will have a single web-based interface which is connected to two back-end servers \(NodeJS\):

1. Front-end Server

* this contains all APIs required by the user interface \(e.g. authentication, signing up, etc ...\)
* running on port 3001

2. Core back-end server: 

* this contains all transaction related APIs \(transaction methods, getting trial balance,etc \)
* running on port 3000

These two servers will communicate with a single MySQL database 

# Setup Guide

This section contains the step-by-step guide to bring a freshly installed Linux Distribution up to speed.
1. [Connecting to a remote instance](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Connecting-to-a-remote-instance)
2. [Install dependencies](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Install-dependencies)
3. [MySQL configuration](https://github.com/MarkdaleMGMT/transaction-methods/wiki/MySQL-configuration)
4. [Setup core back-end and front-end servers](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setup-core-back-end-and-front-end-servers)
5. [NGINX Setup](https://github.com/MarkdaleMGMT/transaction-methods/wiki/NGINX-Setup)
6. [Running Startup Script](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Run-Startup-Script)
7. [Setting Up Dashboard](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setting-Up-Dashboard)
8. **(only for live server)** [Setting Up a Mail Server](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setting-up-a-Mail-Server)
9. **(only for live server)** [Schedule tasks to run periodically](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Running-Scheduled-Tasks)


# Technical Documentation

Below are quick links for developers to refer to:

1. [Project Development & Git Workflow](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Project-Development-&-Git-Workflow) **(must read)**
2. [API Documentation](https://documenter.getpostman.com/view/1176933/RznELeSs)
3. [Updating Project Code](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Updating-Project-Code)
4. [Restore database from backups](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Restoring-Database-from-Backups)

