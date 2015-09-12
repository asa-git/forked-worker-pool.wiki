#The Pool

The Pool is the main object you will interact with, to instanciate and send data to your forked workers.

###Constructor
------------------------------------

####Pool(config)
>Creates a new Pool.
>
>**Parameters:**  
>-	config: Object containing the configuration of the pool: Its properties are :
>
>Property | Type | Required | Description
>:--- | :--- | :---: | :---
>path | String | **yes** | The path of the module representing the worker to be instanciated by the forked node instance.
>size | Integer | **yes** | The number of forked instances this pool should handle.
>*autoStart* | Boolean | no | Indicates if the forked instances should be started during the creation of the pool.<br/>If set to false, use the [start()](#start) method below to start the forked instances.<br/>**Default:** *false*
>
>**Example:**
>```javascript
>var Pool = require('forked-worker-pool').Pool;
>
>var config = { path: './myWorker.js', size: 10, autoStart: true};
>var myPool = new Pool();
>```

###Methods
------------------------------------

####start()
>Starts as many forked instances as required to fullfil the ```config.size``` parameter passed to the constructor of the pool.
>
>**Returns:**  
>The instance of the current Pool.
>
>**Example:**
>```javascript
>myPool.start();
>```

####releaseIdle(*count*)
>Releases idle forked instances from the pool.
>
>**Parameters:**
>-	count: Optional Integer specifying the numbers of instances currently idle to release from the pool. If not supplied all the idle instances will be released.
>
>**Returns:**  
>The number of forked instances effectively released from the pool.
>
>**Example:**
>```javascript
>myPool.releaseIdle(5);
>```

####releaseAll()
>Releases all the forked instances from the pool regardless of their state (busy/idle).
>
>**Note:** All forked instances currently processing their data, will get their assigned data put back on the internal pending work queue.
>
>**Example:**
>```javascript
>myPool.releaseAll();
>```

####send(data)
>Adds a new set of data to be processed.
>
>**Parameters:**
>-	data: Object which will be placed in the internal queue and eventually sent as is to an idle forked instance for processing. **This object must be serializeable into a JSON form.**
>
>**Returns:**  
>The instance of the current Pool.
>
>**Example:**
>```javascript
>myPool.send({ myValue: 'some text', myValues: [ { item: 0 }, {item: 1}]});
>```

####getStatus()
>Returns an object containing the current state of the Pool.
>
>**Returns:**  
>The object returned has the following properties:
>-	workers: Object containing some information regarding the forked instances:
>
>	Property | Type | Description
>	:--- | :--- | :---
>	created | Integer | The number of forked instances currently handled by the pool.
>	idle | Integer | The number of forked instances currently idle.
>	busy | Integer | The number of forked instances currently processing data.
>
>-	jobs: Object containing some information regarding the data processing:
>
>	Property | Type | Description
>	:--- | :--- | :---
>	processed | Integer | The number of data set processed so far.
>	assigned | Integer | The number of data set currently being processed.
>	pending | Integer | The number of data set currently in the queue waiting for an idle forked instance.
>

###Events
------------------------------------

Pools are events emitters. Listeners will be notified of the result of a data set processing along any events occuring on forked instances.

####Event: 'started'
>This event is emitted at most once after a forked instance has been created and is ready to start processing data.  
>Use this event if you want to wait for forked instance(s) to be started before adding data sets to the Pool.
>
>**Parameters:**  
>Listeners registering to this event will receive the following parameters:
>-	pool: The instance of the pool.
>
>**Example:**
>```javascript
>myPool.on('started', function(pool) {
>	// do something if needed
>});
>```

####Event: 'data'
>This event is emitted when a set of data sent to the pool has been processed by one of the forked instance.  
>
>**Parameters:**  
>Listeners registering to this event will receive the following parameters:
>-	pool: The instance of the pool.
>-	data: The original data sent to the pool.
>-	result: The data sent back by the forked instance.
>
>**Example:**
>```javascript
>myPool.on('data', function(pool, data, result) {
>	console.log('Data sent: ', data);
>	console.log('Result   : ', result);
>});
>```

####Event: 'disconnected'
>This event is emitted when one of the forked instance was disconnected from the pool.  
>
>An [exit](#event-exit) event will follow this one after the forked instance has released all its resources and is terminated.
>
>**Parameters:**  
>Listeners registering to this event will receive the following parameters:
>-	pool: The instance of the pool.
>
>**Example:**
>```javascript
>myPool.on('disconnected', function(pool) {
>	console.log('A worker has been disconnected');
>});
>```

####Event: 'exit'
>This event is emitted when one of the forked instance has been terminated.  
>
>**Parameters:**  
>Listeners registering to this event will receive the following parameters:
>-	pool: The instance of the pool.
>
>**Example:**
>```javascript
>myPool.on('exit', function(pool) {
>	console.log('A forked instance has been terminated');
>});
>```

