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
`git clone https://github.com/ltmk/GlanceWebsite.git`

##### 6. Install necessary node packages
* cd to the code directory (GlanceApp)
* Run `npm install`

### Auto start nodejs app on startup
1. Create a /etc/init/node.conf file like [this example] (https://github.com/ltmk/GlanceWebsite/wiki/Example-node.conf) (from [this link] (http://excellencemagentoblog.com/blog/2014/06/10/amazon-ec2-nodejs/)).
2. Add one of the following under "script":
 1. exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
 2. exec /usr/local/bin/node /home/ubuntu/GlanceApp/bin/www
3. Run "sudo start node" to test it (check log from /var/log/node for errors)
4. After restart this should get started automatically
