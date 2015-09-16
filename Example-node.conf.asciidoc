> start on runlevel [2345]
> stop on runlevel [06]
> 
> respawn
> respawn limit 99 5
> #respawn is used to start the nodejs again, even if it fails.
> 
> env NODE_ENV=development
> 
> #script to start before actual script, pre script
> pre-start script
> #cd /home/etech/public_html/pricegenie.in/  #directory where my script is present
> #exec /usr/bin/sudo /usr/bin/git pull -u origin master
> #so that i get latest version of my code always
> end script
> 
> script
> #export HOME="/home/bitnami"
> #exec /usr/bin/sudo /opt/bitnami/nodejs/bin/node /home/etech/public_html/pricegenie.in/node/category.js > letsdance >> /var/log/pg.log 2>&1
> #exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
> exec /usr/local/bin/node /home/ubuntu/BasicWebapp/bin/www
> #exec /usr/bin/nodejs /home/ubuntu/node-js-sample/index.js

> end script