### Open EC2 instance port and SSH access: 

1. Go to the Security Group settings in the left hand navigation (AWS EC2 Console)
2. Find the Security Group that your instance is using (from instance details)
3. Click on Inbound Rules
4. Use the drop down and add a new "Custom TCP Rule"
5. Use the drop down and add a new "SSH" rule with your IP
6. Click save and enjoy

### Install necessary software: 
##### 1. Install git
* `sudo apt-get update`
* `sudo apt-get install -y git-core`

##### 2. Install nodejs
* `curl --silent --location https://deb.nodesource.com/setup_0.12 | sudo bash -`
* `sudo apt-get install --yes nodejs`

##### 3. Install npm 
`sudo apt-get install npm`

##### 4. Install express 
`sudo apt-get install -g express` 

##### 5. Checkout the code
`git clone https://github.com/ltmk/GlanceApp.git`

##### 6. Install MongoDB
* `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`
* `echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`
* `sudo apt-get update`
* `sudo apt-get install -y mongodb-org`
* Follow [this tutorial](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo) to create a DB and add data

##### 7. Install necessary node packages
* cd to the code directory (GlanceApp)
* Run `npm install`

##### 8. Use the remote mongo server (on the main server)
* On your remote server (with mongo daemon running) in /etc/mongod.conf comment out `bind_ip = 127.0.0.1`
* Make sure mongo DB port (27017) on the remote server is accessible from this server (security group settings)
* Try connecting to remote mongod by running `mongo <remote-server>:27017/testDB` in cmd
* Query for the DB data by running `db.spotcollection.find().pretty()` in mongo CLI
* Open app.js
* Change `var db = monk('localhost:27017/testDB');` to `var db = monk('<remote-server>:27017/testDB');`

### Auto start nodejs app on startup
1. Create a /etc/init/node.conf file like [this example] (https://github.com/ltmk/GlanceApp/wiki/Example-node.conf) (from [this link] (http://excellencemagentoblog.com/blog/2014/06/10/amazon-ec2-nodejs/)).
2. Add one of the following under "script":
 1. exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
 2. exec /usr/local/bin/node /home/ubuntu/GlanceApp/bin/www
3. Run "sudo start node" to test it (check log from /var/log/node for errors)
4. After restart this should get started automatically


### Auto start MongoDB daemon on startup
1. Edit /etc/mongod.conf and change the dbpath to the path of the data folder in your app (~/GlanceApp/data here)
2. To make DB files in the DB folder (dppath) accessible by mongodb, run the following commands ([found here](http://stackoverflow.com/a/22623543)): 
 1. "sudo chown -R mongodb %dbpath%"
 2. "sudo chgrp -R mongodb %dbpath%"
