
Every job have to follow the `NotifierInterface`.  
It looks like this:  
  
```javascript
module.exports = {
    "getName": function() {},
    "getVersion": function() {},
    "sendError": function(string, callback) {},
    "sendSuccess": function(string, time, callback) {}
    "sendMessage": function(string, callback) {}
}
```
  
######`getName` & `getVersion`  
These two methods works exactly the same as the two for `jobs`.  
Returns strings, `getVersion` preferably in the following formate: `#.#.#.#` and the `getName` preferably similar to its filename.  
  
######`sendError`
This method will recieve a string and a callback as params.  
The string will contain a error message from a job.  
This is where the notifier kicks in, it will do its job to notifiy whatever service it is you have decided to let it talk to!  
Whenever its done, the callback have to be called. No params are needed.  

######`sendSuccess` 
Whenever a job is successfully done, it will call this method on all notifiers.  
The `string` param is the message/output that the job produced, the `time` param is the time it took to execute the job (in ms).  
And the `callback` param is just a callback that has to be fired when the notifier is done.

######`sendMessage`
This method is not used by the application yet.  
Its intended to be used to pass any message that the jobs find interesting to pass to notifiers.  
The method need to exist to keep the script working whenever the API change is made to introduce the usage of this.  
But it don't really have to do anything yet (even though you probably want it to, for when its used in the future).  


#### Examples
For a very basic Notifier example, check out the scripts in the examples folder.