##### Install MongoDB
* `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10`
* `echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list`
* `sudo apt-get update`
* `sudo apt-get install -y mongodb-org`
* Follow [this tutorial](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo) to create a DB and add data


#### Connect to remote mongo DB CLI 
on the command line run:

`mongo ec2-54-148-250-227.us-west-2.compute.amazonaws.com:27017/testDB`

#### Insert data 
Example: 

`db.spotcollection.insert({"name" : "Starbucks", "index" : "Starbucks-Irvine-2", "aspects" : { "Wifi" : { "rating" : 1, "count" : 80 }, "Staff" : { "rating" : 4, "count" : 96 }, "Coffee" : { "rating" : 3, "count" : 102 }, "Overall" : { "rating" : 2.5, "count" : 149 } }, "Image" : "https://s3-us-west-2.amazonaws.com/spot-images/Spot2.png", "address" : { "Street" : "38 Prism", "City" : "Irvine", "State" : "CA", "Zip" : 92618 }, "Location" : { "type" : "Point", "coordinates" : [ -117.750425, 33.653127 ] }})`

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

