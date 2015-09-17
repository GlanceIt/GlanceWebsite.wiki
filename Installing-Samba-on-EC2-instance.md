##### Installing Samba Server
To install Samba and all necessary files, run the following from the command line

`sudo apt-get install samba`

##### Configure a Samba User
Now that samba is installed we have to configure a Samba user. It is important to note that the username you use must already exist on the machine. You can determine your current user by running $ echo $USER in the command line.

`sudo smbpasswd -a [your username]`

##### Specifying File Shares
Samba is installed and we have a configured user. Now you have to configure some file shares. A file share is basically just the directory you want to mount when you connect to the Samba server.

In /etc/samba/smb.conf, add the following to the end of the file:
/path/to/directory = /home/ubuntu

`[name of share]
        comment = File Shares
        path = /path/to/directory
        public = no
        valid users = $yourusername
        writable = yes
        browseable = yes
        create mask = 0765
        veto files = /._*/.DS_Store/
        delete veto files = yes`

##### Optional: Optimizing Samba
To speed up the start of transfers, add the following lines in In /etc/samba/smb.conf, under the [global] section  

`socket options = TCP_NODELAY IPTOS_LOWDELAY SO_RCVBUF=65536 SO_SNDBUF=65536`

##### Restarting Samba
In order for all changes to take effect you have to restart Samba

`sudo /etc/init.d/smbd restart`

##### Open Up The Necessary Ports
1. Edit inbound security rules on your instance
2. Add "Custom TCP Rule" and "Custom UDP Rule" for port 445
3. Add "Custom TCP Rule" and "Custom UDP Rule" for ports 137-139
These ports are blocked by default

##### Connect to Samba
1. Open Finder app
2. Type in 'smb://[your.server.com]'
3. Click Connect
4. Samba will prompt you for user and password (we created password above)
5. Samba will now ask what share you want to mount. 

That's it!

More Details [here](http://mpriscella.com/installing-samba-on-your-ec2-instance/)
