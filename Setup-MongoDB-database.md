##### Install MongoDB
* `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`
* `echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`
* `sudo apt-get update`
* `sudo apt-get install -y mongodb-org`
* run mongod in a separate tab to start the mongo daemon 
* Follow [this tutorial](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo) to create a DB and add data

#### Connect to mongo DB CLI 
on the command line run:
`mongo localhost:27017/spotDB`

#### Insert data 
Example: 

`db.spotcollection.insert({ "_id" : ObjectId("55f8396599de16a96789e0e2"), "name" : "Starbucks", "index" : "Starbucks-Irvine-1", "aspects" : { "Wifi" : { "rating" : 3, "count" : 150 }, "Staff" : { "rating" : 3, "count" : 155 }, "Coffee" : { "rating" : 3, "count" : 140 }, "Seating" : { "rating" : 2.5, "count" : 180 }, "Parking" : { "rating" : 3, "count" : 105 }, "Overall" : { "rating" : 3, "count" : 206 } }, "Image" : "https://s3-us-west-2.amazonaws.com/spot-images/Spot1.png", "address" : { "Street" : "6364 Irvine Blvd", "City" : "Irvine", "State" : "CA", "Zip" : 92620 }, "Location" : { "type" : "Point", "coordinates" : [ -117.740779, 33.697333 ] } })`

#### Create 2dSphere index 
in mongo CLI, run:

`db.spotcollection.createIndex({"Location": "2dsphere"})`

the output should look like: 
`{
	"createdCollectionAutomatically" : false,
	"numIndexesBefore" : 1,
	"numIndexesAfter" : 2,
	"ok" : 1
}`

To verify that the index is created, run: 

`db.spotcollection.getIndexes()`

the output should look like: 

`[
	{
		"v" : 1,
		"key" : {
			"_id" : 1
		},
		"name" : "_id_",
		"ns" : "testDB.spotcollection"
	},
	{
		"v" : 1,
		"key" : {
			"Location" : "2dsphere"
		},
		"name" : "Location_2dsphere",
		"ns" : "testDB.spotcollection",
		"2dsphereIndexVersion" : 2
	}
]
`

#### Sort spots on distance 
in the mongo CLI, run:

`db.spotcollection.aggregate([{$geoNear: {near: {type: "Point", coordinates: [-117.751724, 33.650691]}, distanceField: "dist.calculated", num: 5, spherical: true}}])`

in mongo CLI, run:

`db.runCommand({geoNear: "spotcollection",  near: {type: "Point", coordinates: [-117.751724, 33.650691]}, spherical: true})`

### Auto start MongoDB daemon on startup
1. create a /data folder in your project folder. Then to make DB files in the DB folder (dppath) accessible by mongodb, run the following commands ([found here](http://stackoverflow.com/a/22623543)): 
 1. "sudo chown -R mongodb %dbpath%"
 2. "sudo chgrp -R mongodb %dbpath%"

2. Edit /etc/mongod.conf and change the dbpath to the path of the data folder in your app (~/GlanceApp/data here)
3. run `sudo service mongod start`

##### Use the remote mongo server (on the main server)
* On your remote server (with mongo daemon running) in /etc/mongod.conf comment out `bind_ip = 127.0.0.1`
* Make sure mongo DB port (27017) on the remote server is accessible from this server (security group settings)
* Try connecting to remote mongod by running `mongo <remote-server>:27017/testDB` in cmd: 
example: `mongo ec2-54-148-250-227.us-west-2.compute.amazonaws.com:27017/testDB`

* Query for the DB data by running `db.spotcollection.find().pretty()` in mongo CLI
* Open app.js
* Change `var db = monk('localhost:27017/testDB');` to `var db = monk('<remote-server>:27017/testDB');`

