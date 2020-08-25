# MongoDB
* Find all users whose names correspond to JadeOSull and Claire  ==>  db.users.find({name: {$in: ["JadeOSull", "Claire"]} } )
* Find all users whose name is JadeOSull ==>  db.users.find( {name: "JadeOSull"} )
* Find all Cafes in Clare ==>  db.cafes.find({ 'location' : 'Clare' } )
* 

Useful Links
* [Nested Arrays in MongoDB](https://stackoverflow.com/questions/17303833/mongodb-nested-array-query)


