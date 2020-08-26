# MongoDB
* Find all users whose names correspond to JadeOSull and Claire  ==>  db.users.find({name: {$in: ["JadeOSull", "Claire"]} } )
* Find all users whose name is JadeOSull ==>  db.users.find( {name: "JadeOSull"} )
* Find all Cafes in Clare ==>  db.cafes.find({ 'location' : 'Clare' } )
* Find just the names of users in the users collection ==>  db.users.find({}, {"name": 1 });
* Find just the ids of users in the users collection ==>  db.users.find({}, {"_id": 1 });
* Find just the name and password, but ignore _id ==> db.users.find({}, {"_id" : 0, "name": 1 , 'password' : 1} );
* Find all the field except image, including nested reviews ==> db.cafes.find({}, {"_id" : 0, "name": 1, "location" : 1, "address" : 1, "reviews" : 1 } );
* How to drop a collection db.cafescollection.drop()

## Useful Links
* [Nested Arrays in MongoDB](https://stackoverflow.com/questions/17303833/mongodb-nested-array-query)
* [Tutorial showing MQL for nested documents](https://docs.mongodb.com/manual/tutorial/query-embedded-documents/)


# Flask
## Useful Links
* [Very code tutorial on Flask](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iii-web-forms) 