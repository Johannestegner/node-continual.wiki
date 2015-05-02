#### Jobs
Every job need to follow the `JobInterface`.  
And it looks like this:  

```javascript
module.exports {
    runJob: function(callback) {},
    getName: function() {},
    getVersion: function() {},
    getDescription: function() {}
};
```
 
######`getDescription`
`getDescrioption` should return a string describing the plugin.  
As of now (<=1.0.0.0) this method is not used in, but it will be in the future, so please implement it to keep it runnable even after this is implemented.

######`getVersion`
`getVersion` should return a string value version number.  
Personally I prefer a three of four digit versioning seperated with dots, e.g., `1.0.0.0`.  
But whatever floats your boat. As long as it is a string.  
  
######`getName`
`getName` Should return the name of the script as a string.  
Preferably use the same name as the scripts file (or at least something that is similar) to not cause confisuion!

  
######`runJob`
`runJob` methid is where the logic is supposed to be.  
You can do whatever you want here, as long as it calls the provided callback when its done.  
Callback should be called with the following parameters:  
  
`error` - If an error, this needs to be set with the error message, else it should be set to undefined.  
`message` - If no error, this should be the result message.  
`time` - The time it took to execute the job, in ms.  
  
So, your `runJob` function should look something like:

```javascript
MyScript.prototype.runJob = function runJob(callback) {
    var start = (new Date().getTime());
    // Crazy code that makes all kinds of nasty stuff!
    callback(error, message,  (new Date().getTime()) - start);
}
```
  
Thats it. Its not harder than that!  


#### Examples  
For a very basic Job example, check out the scripts in the examples folder.