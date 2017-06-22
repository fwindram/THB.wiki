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