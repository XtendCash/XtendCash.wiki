XtendCash service node guide

Service nodes are full nodes of the XtendCash Network, it becomes a service node when the owner locks away XTNC for a certain period. Please note that some of the references are from the Loki service node guide. Service nodes was introduced to the Cryptonote Protocol by Loki. 

Please note that you will need to stay up to date with the XtendCash network. If you run a service node, always check if there is any new updates on the network.

# Step 1 - Get your server 
Choosing a server to run your service node is one of the most important steps. If your server is not reliable your node may be disconnected and your coins will stay locked for 30 days.

We recommend a VPS with the follow specifications
* 20 GB solid state drive
* At least 2GB of ram
* A stable and fast connection

We recommend the following server providers, however it's still your choice. 
* Hetzner
* Digital Ocean
* OVH
* Feral Hosting

Please note that these are just recommendations and we do not endorse any of the server providers. When Choosing your operating server please use Ubuntu 16.04 64 bit or Ubuntu 18.04 64.

# Step 2 - Time to prepare your server
With most providers you will receive an email with your VPS login details. To access your server you will need software such as PuTTY. This goes for Windows and Mac users. For Linux you can just use terminal. 
Windows and Mac users can download PuTTY here: [https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
![](http://imgur.com/jUvzeBH)

First thing you want to do after logging into your server is creating a non root user. This can be done by following the code below.

`adduser <username>`

You can replace Username with your service node name, this can be anything but for this guide we will use snode. Please see the code below.

`adduser snode`

You will now be prompted to enter the password for the new user created. Please don't use the root password here. Now that you have created a new user and give it a password we will go ahead giving the user admin privileges. 

`usermod -aG sudo snode`

`su - snode`

Please close the session now and reopen. This time we will login to your VPS with the newly created user.
Now that we have logged in with our new user, we will update the server packages. Please follow the code below

`sudo apt update`

Once it's complete we will fetch new versions of any packages on your server

`sudo apt upgrade`

If you get a prompt with options to select, please select **install the package maintainer’s version**

Now that the system is up to date we can continue to the next steps.

# Step 3 - Download the XtendCash binaries
We will now start by downloading the latest binaries. Please follow the code below.

`wget https://github.com/XtendCash/XtendCash/releases/download/v1.0.1/xtendcash-linux64.tar.bz2`

Now that we have download the latest binaries, we need to extract it.

`tar -xvf xtendcash-linux64.tar.bz2`

You will now see the files being extracted. After it completed we will go to the extracted folder.

`cd xtendcash-linux64`

You can run the command `ls` to see if all files are extracted. We can now continue to the next step.

# Step 4 - Run the service node daemon
First thing we will want to do is make sure when the VPS gets restarted or goes down temporarily our service node starts up again. First we will create the service file.

`sudo nano /etc/systemd/system/xtendcashd.service`

Now you need to copy the text below and paste it into your new file

`[Unit]`
`Description=xtendcashd service node`
`After=network-online.target`

`[Service]`
`Type=simple`
`User=snode`
`ExecStart=/home/snode/xtendcash/xtendcashd --non-interactive --service-node`
`Restart=always`
`RestartSec=30s`

`[Install]`
`WantedBy=multi-user.target`


Please note that you will need to change your username and location. Once completed you can save the file and exit(**CTRL+X -> Y -> ENTER.**)

You can now reload the systemd manager

`sudo systemctl daemon-reload`

Enable XtendCash service

`sudo systemctl enable xtendcashd.service`

Now start XtendCashd service

`sudo systemctl start xtendcashd.service`

Your daemon will now start the syncing process, we can now go on towards the next step.

# Step 5 - Open your wallet

This wallet should not be ran on your server. You should now download the CLI wallet.

Windows: [https://github.com/XtendCash/XtendCash/releases/download/v1.0.1/xtendcash-win64.zip](https://github.com/XtendCash/XtendCash/releases/download/v1.0.1/xtendcash-win64.zip)

Linux: [https://github.com/XtendCash/XtendCash/releases/download/v1.0.1/xtendcash-linux64.tar.bz2](https://github.com/XtendCash/XtendCash/releases/download/v1.0.1/xtendcash-linux64.tar.bz2)


