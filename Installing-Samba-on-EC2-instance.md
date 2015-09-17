##### Installing Samba Server
To install Samba and all necessary files, run the following from the command line
`sudo apt-get install samba`

##### Configure a Samba User
Now that samba is installed we have to configure a Samba user. It is important to note that the username you use must already exist on the machine. You can determine your current user by running $ echo $USER in the command line.
'sudo smbpasswd -a [your username]'

##### Specifying File Shares