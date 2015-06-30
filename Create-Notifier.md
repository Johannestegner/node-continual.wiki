A Notifier is a nodejs module script which needs to follow the Notifier interface:

```typescript
// Typescript:
interface INotifier {
  getName(): string;
  getVersion(): string;
  sendError(error: string, done: () => void): void;
  sendSuccess(message: string, time: number, done: () => void): void;
  sendMessage(message: string, done: () => void): void;
}

// Or in plain JavaScript:
var INotifier = {
    "getName": function() {},
    "getVersion": function() {},
    "sendError": function(string, callback) {},
    "sendSuccess": function(string, time, callback) {}
    "sendMessage": function(string, callback) {} 
}
```
Each function **should** be implemented.  
  
##### `getName`
The `getName` method returns the name of the notifier as a string.  
The name is up to the creator of the script, name it whatever you feel like!  

##### `getVersion`
The `getVersion` method returns a version string, this string should specify which version of the script it is, use whichever versioning 
system you prefer, personally I like to go with the [Semantic Versioning](http://semver.org/) system (Major.Minor.Patch), but its up to the author.

##### `sendError`
The `sendError` method should accept a string value (error message) and a callback function (no params) which should be fired whenever the notifier is done.  
A task that fails will report to the notifier via this method.  

##### `sendSuccess`
The `sendSuccess` method should accept a string value (the succress message), a number value (time the task took) and a callback (no params) to be fired when the notifier is done.  
A task that succeeds will report to the notifier via this method.  
  
##### `sendMessage`
This method is not yet used by continual, but to keep the notifiers safe for future releases, implement this.  
The `sendMessage` method takes a string value (message) and a callback function (no params) which should be fired whenever the notifier is done.

----

Example notifier:

```javascript
var ConsoleNotifier = function ConsoleNotifier() { };

ConsoleNotifier.prototype.getName = function () {
  return "ConsoleNotifier";
};

ConsoleNotifier.prototype.getVersion = function () {
  return "1.0.0" 
};

ConsoleNotifier.prototype.sendError = function sendError(str, callback) {
  // This notifier is quite basic, we just print the message to the console!
  console.error(str);
  // Then fire the callback!
  callback();
};

ConsoleNotifier.prototype.sendSuccess = function sendSuccess(str, time, callback) {
  // This notifier is quite basic, we just print the message to the console!
  console.log('Job done!');
  console.log(str);
  console.log('Took %d ms to complete.', time);
  // Then fire the callback!
  callback();
};

ConsoleNotifier.prototype.sendMessage = function sendMessage(str, callback) {
  console.log('Message: ' + str);
  callback();
};
 
module.exports = new ConsoleNotifier();
```