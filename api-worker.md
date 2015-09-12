#The Worker

Forked Workers are classes handling the processing of data sent to pools, in forked node instances.

As such, you should never create or interact with a Forked Worker class directly in the same instance running your pool.  
Forked Workers should be created in separate module (ie separate js file) with whatever is needed for the data processing they are meant to handle.  
The module would then be passed as one of the configuration parameters of your pool via its path, which in turn will handle the creation of node instances loading the workers.


###Constructor
------------------------------------

####ForkedWorker()
>Creates a new Forked Worker.
>
>**Example:**
>```javascript
>var ForkedWorker = require('forked-worker-pool').ForkedWorker;
>
>var myWorker = new ForkedWorker();
>```

###Methods
------------------------------------

####Start()
>Notifies the pool that the worker has been initialized and is ready to receive data to be processed.
>
>**Note: This method must be called at most once when the worker has been initialized.**
>
>**Example:**
>```javascript
>myWorker.start();
>```

###Events
------------------------------------

Forked Workers are events emitters to which you have to register listeners to interact with.

####Event: 'data'
>This event is emitted when a new set of data has been assigned to this worker for processing by the pool.  
>
>**Parameters:**  
>Listeners registering to this event will receive the following parameters:
>
>Property | type | Description
>:--- | :--- | :---
>data | Object | The object received by the pool to be processed.
>callback | Function | The callback to use when notifying the pool of the processing results.
>
>This callback accepts 2 parameters:
>
>Property | type | Description
>:--- | :--- | :---
>err | Error | The error raised during the processing if any was encountered.
>data | Object | The object resulting from the data processing.
>
>**Notes:**
>-	No more data will be sent to the current worker until the callback has been used to return the processing result to the pool.
>-	The data parameter in the callback will be ignored if a error has been supplied.  
>
>**Example:**
>```javascript
>myWorker.on('data', function(data, callback) {
>	try {
>		// process the incoming data
>		var result = processIncomingData(data);
>
>		// send back the result
>		callback(null, result);
>	} catch(err) {
>		// something broke ...
>		callback(err);
>		//NOTE: if the error requires this worker to be terminated
>		//uncomment the next line.
>		//process.exit(1);
>	}
>});
>```

####Event: 'disconnect'
>This event is emitted when the current node instance will be terminated.  
>
>*Use this event if you need to close any opened resources you may have.*
>
>**Example:**
>```javascript
>myWorker.on('disconnect', function() {
>	closeMyFileResources();
>});
>```

