#### Connect to remote mongo DB server 
on the command line run:

`mongo ec2-54-148-250-227.us-west-2.compute.amazonaws.com:27017/testDB`

#### Insert data 
Example: 

`db.spotcollection.insert({"name" : "Starbucks-Irvine-4", "aspects" : { "Wifi" : { "rating" : 2, "count" : 245 }, "Staff" : { "rating" : 3, "count" : 271 }, "Coffee" : { "rating" : 2, "count" : 218 }, "Overall" : { "rating" : 3, "count" : 260 } }, "Image" : "https://s3-us-west-2.amazonaws.com/spot-images/Spot4.png", "address" : { "Street" : "4545 Campus Drive", "City" : "Irvine", "State" : "CA", "Zip" : "92612" }, "Location" : { "type" : "Point", "coordinates" : [ -117.830849, 33.649119] }})`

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

