A task is a nodejs module script which needs to follow the Task interface:

```typescript
// TypeScript:
interface ITask {
  getName(): string;
  getVersion(): string;
  getDescription(): string;
  runTask(done: (error: string, message: string, time: number) => void): void;  
}

// Or in oplain JavaScript:
var ITask = {
  "getName": function() {},
  "getVersion": function() {},
  "getDescription": function() {},
  "runTask": function(callback) {}
};
```
Each method **should** be implemented.  
  
##### `getName`
The `getName` method returns the name of the task as a string.
The name is up to the creator of the script, name it whatever you feel like!

##### `getVersion`
The `getVersion` method returns a version string, this string should specify which version of the script it is, use whichever versioning 
system you prefer, personally I like to go with the [Semantic Versioning](http://semver.org/) system (Major.Minor.Patch), but its up to the author.

##### `getDescription`
This method is not yet used by continual, but to keep the tasks safe for future releases, implement this.  
The `getDescription` method returns a string with a brief description of the task.  

##### `runTask`
The `runTask` method should accept a callback as the only param.  

In the `runTask` method, the logic of the task is supposed to be ran.  
Virtually anything can be done in the method, its up to the author, but whenever the task is done, the callback should be fired.  
  
The callback follows this interface:  
  
```javascript
function Callback(error, message, time) {};
```
  
Where `error` should be null if no error occurred, `message` should contain a message to be passed to the notifiers, and `time` should be the time it took to run the task.  
  
----

Example task:

```javascript
var WhatTimeIsIt = function WhatTimeIsIt() { };

WhatTimeIsIt.prototype.runTask = function runJob(callback) {
    var start = (new Date().getTime());
    callback(null, new Date(), (new Date().getTime()) - start);
};

WhatTimeIsIt.prototype.getDescription = function getDescription() {
    return 'A small script that tells you the time.';
};

WhatTimeIsIt.prototype.getName = function getName() { 
  return 'WhatTimeIsIt'; 
};

WhatTimeIsIt.prototype.getVersion = function getVersion() { 
  return '1.0.0'; 
};

module.exports = new WhatTimeIsIt();
```
