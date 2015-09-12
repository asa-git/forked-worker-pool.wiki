#Example

#The silly one
The following example is a silly one allowing us to sum 2 numbers.

First the worker:  
Create a file 'myworker.js' with the following content:
```javascript
var ForkedWorker = require('forked-worker-pool').ForkedWorker;

new ForkedWorker()
	// register our callback to receive the data from the pool
	.on('data', function(data, callback) {
		// data will contain the property a and b to sum.
		// we will return an object with the property c containing the result.
		callback(null, { c: (data.a + data.b) });
	})
	// and notify the pool we are ready !
	.start();
```

Now that our worker is created, let's create our main application handling the pool and sending the data to our workers.

Create a file 'main.js' with the following content:
```javascript
var Pool = require('forked-worker-pool').Pool;

// create the pool and start the 2 forked instances at the same time
var config = { path: './myworker.js', size: 2, autoStart: true };
new Pool(config)
	// let's wait until all 10 instances are idles
	// before sending the jobs.
	.on('started', function(thePool) {
		if (thePool.getStatus().workers.idle === config.size) {
			// send the jobs
			for (var a=0; a<9; a++) {
				thePool.send({ a: a, b: (a+1) });
			}
		}
	})
	// display the result on the console
	// and shutdown the program when no more processing
	// is needed.
	.on('data', function(thePool, data, result) {
		console.log(data.a + ' + ' + data.b + ' = ' + result.c);
		var jobs = thePool.getStatus().jobs;
		if (jobs.assigned === 0 && jobs.pending === 0) {
			thePool.releaseAll();
		}
	});
```

If you run the main.js application you will then get the following in the console:
```
0 + 1 = 1
1 + 2 = 3
2 + 3 = 5
3 + 4 = 7
4 + 5 = 9
5 + 6 = 11
6 + 7 = 13
7 + 8 = 15
8 + 9 = 17
```