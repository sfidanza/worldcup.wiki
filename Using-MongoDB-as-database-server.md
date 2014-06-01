## Install MongoDB on Windows
* http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/

The process is described in the link above, but it could be clearer. To summarize:
* Download the (big) MongoDB zip
* Unzip so you have, for example: `C:\mongodb\bin`
* Create a `data\` subfolder in `C:\mongodb` (or anywhere else)
* Create a `log\` subfolder in `C:\mongodb` (or anywhere else)
* Create a `mongodb.conf` file in `C:\mongodb`, with the following contents:

mongodb.conf

    systemLog:
       destination: file
       path: "C:\\mongodb\\log\\mongodb.log"
       quiet: true
       logAppend: true
    storage:
       dbPath: "C:\\mongodb\\data"

You can now start the MongoDB daemon with

    "C:\MongoDB\bin\mongod.exe" --config "C:\MongoDB\mongodb.conf"

You can try and play with other options presented in the official page, but this should get you going. To check that it runs correctly, run in a command line:

    C:\MongoDB\bin\mongo.exe

You can just type `show dbs` to see a result. Follow the Getting Started page to do more:
* http://docs.mongodb.org/manual/tutorial/getting-started/


## Install MongoDB on Ubuntu
The official page is pretty clear for the Ubuntu install:
* http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/


## Accessing the DB from your node scripts
The MongoDB daemon will listen on port 12027 by default. You can configure this in your mongodb.conf (`net.port`):
* http://docs.mongodb.org/manual/reference/configuration-options/

Then, you can use the `mongodb` module to access it:

    npm install mongodb --save

For example in your main script like this:

    var http = require("http");
    var MongoClient = require('mongodb').MongoClient;
    
    MongoClient.connect('mongodb://127.0.0.1:27017/test', function(err, db) {
    	if (err) throw err;
    	http.createServer(function(request, response) {
    		// you can use the db object
    		...
    	}).listen(9090);
    });

In this code, we are connecting to the `test` database (through the pseudo-url syntax). We never close the connection, and instead pass it through to any request to reuse it. The driver will transparently handle a pool of connections so requests are not blocked.

Inside a database, the documents are stored in collections, that are like tables in classic SQL databases. You access the collection object simply with:

    	var collection = db.collection('users');

And you can then do `collection.insert()`, `collection.find()`, `collection.update()`, ... Just check the [official api](https://github.com/mongodb/node-mongodb-native), and keep in mind all of these are asynchronous. Feel free to check wrappers over that driver. So far, I did not need any.


## Remote management of your production database
Since I am a GUI guy (and used to mysql), I also installed MongoVUE (.net GUI application to interact with your data):
* http://www.mongovue.com/

This app is great: it gives you a simple access to your local DB, and also to your remote DB through SSH tunneling. Just do not use the embedded SHH tunnel, (I could not make it work on version 1.6.9.0), but use putty instead:
* http://stackoverflow.com/questions/12695471/setting-up-centos-firewall-for-remote-mongovue-gui-access
* http://www.mongovue.com/2011/08/04/mongovue-connection-to-remote-server-over-ssh/

The very good thing about it is that I can synchronize data back and forth between my local and production server, with the very easy to use copy collection feature.
