# Bot Setup
This guide will walk you through setting up THB on a Raspberry Pi or other Linux machine. It assumes a basic-medium level of experience with Linux, though the instructions should be robust enough for even a new user to set up a bot.

In this demo I will be setting up a bot called **mybot** on my Raspberry Pi (called **dewberry**) using the THB code.

## Prerequisites
To set up a bot on a Linux box, you will need a few things.
### Hardware
* Linux Machine (e.g. Raspberry Pi)
* Internet connection (this may seem obvious, but sometimes with a new raspberry pi it can be easy to forget to set up any wireless features and then unplug the ethernet cable)

### Software
* Linux distribution (Raspbian on a RasPi is an easy shout)
* Git
* Python 3
  * pip
  * virtualenv
* PuTTY/SuperPuTTY (if you are wishing to control this all from your main Windows PC)

## Basic Machine Setup
First we need to set up the Linux machine. If you are already running other bots on this machine, you likely can skip these steps, but still give them a read to check.


1. Log on to your machine using your Linux username.
2. Switch user to root (yes I know this is not something you'd usually wish to have enabled, but it does make things easier in the setup phase.  
```
pi@dewberry:~ $ sudo su
```

3. Install any main prerequisites using apt-get as you would install any package.  
```
root@dewberry:/home/pi# apt-get install git
```

4. Install virtualenv using the following command:  
```
root@dewberry:/home/pi# pip3 install virtualenv
```

## Adding a new user
It is a good idea on Linux to run each program or bot as a separate user. This can make permissions much less of a headache to manage and also will improve the general security of your box.


1. To add a new user, simply enter `adduser mybot` as root.  
You will be required to set up a password, but all other information is not necessary so you can just enter through.  

2. Next enter `su - mybot` to switch user to your new bot (or open a new session to the Pi and log in with mybot.  

```
root@dewberry:/home/pi# adduser mybot
Adding user `mybot' ...
Adding new group `mybot' (1003) ...
Adding new user `mybot' (1003) with group `mybot' ...
Creating home directory `/home/mybot' ...
Copying files from `/etc/skel' ...
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
Changing the user information for mybot
Enter the new value, or press ENTER for the default
        Full Name []:
        Room Number []:
        Work Phone []:
        Home Phone []:
        Other []:
Is the information correct? [Y/n] Y
root@dewberry:/home/pi# su - mybot
mybot@dewberry:~ $
```

## Cloning the GitHub repo
The easiest way to get hold of the latest version of the bot code is to clone it from GitHub. Here we will clone the repo and set up the surrounding data structures.

1. First of all make a new directory in the `/home/mybot/` area (which you should already be in). You need to do this as git will not allow you to clone into a populated directory, and your bot's home directory contains various files necessary to function properly.  
Use the command `mkdir bot` to make the bot directory, then `cd bot/` to enter that new dir.

2. Next enter `git clone https://github.com/skeletorfw/THB/ .` to clone the git repo to your new folder.

3. Now set up the other required folders (_log_ and _data_) in the `/home/mybot/bot/` directory. Using `mkdir`.
`mkdir log`  
`mkdir data`  

```
mybot@dewberry:~ $ mkdir bot
mybot@dewberry:~ $ cd bot/
mybot@dewberry:~/bot $ git clone https://github.com/skeletorfw/THB/ .
Cloning into '.'...
remote: Counting objects: 97, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 97 (delta 3), reused 8 (delta 3), pack-reused 88
Unpacking objects: 100% (97/97), done.
Checking connectivity... done.
mybot@dewberry:~/bot $ mkdir log
mybot@dewberry:~/bot $ mkdir bot
mybot@dewberry:~/bot $ ls -l
total 68
drwxr-xr-x 2 mybot mybot  4096 Jun 22 20:22 bot
-rw-r--r-- 1 mybot mybot    30 Jun 22 20:22 CHANGELOG.md
-rw-r--r-- 1 mybot mybot   506 Jun 22 20:22 dummy.ini
-rw-r--r-- 1 mybot mybot 35140 Jun 22 20:22 LICENSE
drwxr-xr-x 2 mybot mybot  4096 Jun 22 20:22 log
-rw-r--r-- 1 mybot mybot  3887 Jun 22 20:22 README.md
-rw-r--r-- 1 mybot mybot  8192 Jun 22 20:22 THB.py
drwxr-xr-x 2 mybot mybot  4096 Jun 22 20:22 tools
mybot@dewberry:~/bot $
```

## Setting up the virtualenv
A virtualenv is a way to have a fully-enclosed python distribution. This allows you to maintain multiple different sets of (sometimes conflicting) python requirements without much hassle.

1. Create the virtualenv using the command `virtualenv env --python=python3.4`  
_Note, you may have a different version of Python 3 on your machine, in which case substitute that for python3.4. You can check this by running the command `python3 --version`_

2. Activate the new virtualenv by using `source env/bin/activate`.  
This makes sure that any python-specific commands you run from hereon in will install into the virtualenv.

3. Next install the required Python modules using `pip install -r /home/mybot/bot/requirements.txt`.  
This will make sure you have all the packages required to run the bot (such as PRAW.)

```
mybot@dewberry:~/bot $ virtualenv env --python=python3.4
Running virtualenv with interpreter /usr/bin/python3.4
Using base prefix '/usr'
New python executable in /home/mybot/bot/env/bin/python3.4
Also creating executable in /home/mybot/bot/env/bin/python
Installing setuptools, pip, wheel...done.
mybot@dewberry:~/bot $ source env/bin/activate
(env) mybot@dewberry:~/bot $ pip install -r /home/mybot/bot/requirements.txt
Collecting appdirs==1.4.3 (from -r /home/mybot/bot/requirements.txt (line 1))
  Downloading appdirs-1.4.3-py2.py3-none-any.whl
Collecting packaging==16.8 (from -r /home/mybot/bot/requirements.txt (line 2))
  Downloading packaging-16.8-py2.py3-none-any.whl
Collecting praw==4.5.0 (from -r /home/mybot/bot/requirements.txt (line 3))
  Downloading praw-4.5.0-py2.py3-none-any.whl (85kB)
    100% |████████████████████████████████| 92kB 1.5MB/s
Collecting prawcore==0.10.1 (from -r /home/mybot/bot/requirements.txt (line 4))
  Downloading prawcore-0.10.1-py2.py3-none-any.whl
Collecting pyparsing==2.2.0 (from -r /home/mybot/bot/requirements.txt (line 5))
  Downloading pyparsing-2.2.0-py2.py3-none-any.whl (56kB)
    100% |████████████████████████████████| 61kB 1.8MB/s
Collecting requests==2.13.0 (from -r /home/mybot/bot/requirements.txt (line 6))
  Downloading requests-2.13.0-py2.py3-none-any.whl (584kB)
    100% |████████████████████████████████| 593kB 469kB/s
Collecting six==1.10.0 (from -r /home/mybot/bot/requirements.txt (line 7))
  Downloading six-1.10.0-py2.py3-none-any.whl
Collecting update-checker==0.16 (from -r /home/mybot/bot/requirements.txt (line 8))
  Downloading update_checker-0.16-py2.py3-none-any.whl
Installing collected packages: appdirs, pyparsing, six, packaging, requests, prawcore, update-checker, praw
Successfully installed appdirs-1.4.3 packaging-16.8 praw-4.5.0 prawcore-0.10.1 pyparsing-2.2.0 requests-2.13.0 six-1.10.0 update-checker-0.16
(env) mybot@dewberry:~/bot $
```