## JobInterface
Every job have to implement the following interface:

```javascript
/**
 *
 * @constructor
 */
var JobInterface = function JobInterface() { };

/**
 * Run the job.
 * @param {function} callback Callback to fire on done: function(error, message, time) - where error should be undefined if no error and message is the message passed to the notifier.
 */
JobInterface.prototype.runJob = function runJob(callback) { callback('Not implemented.', undefined, 0.0) };

/**
 * Fetch job name.
 * @returns {string} name
 */
JobInterface.prototype.getName = function getName() { return ''; };

/**
 * Fetch job version
 * @returns {string} Version as string ('x.x.x.x')
 */
JobInterface.prototype.getVersion = function getVersion() { return '0.0.0.0'; };

module.exports = new JobInterface();
```


## NotifierInterface
Every notifier have to implement the following interface:

```javascript
/**
 * @constructor
 */
var NotifierInterface = function NotifierInterface() { };

/**
 * Fetches the name of the notifier.
 * @returns {string} Notifier name.
 */
NotifierInterface.prototype.getName = function() { return ""; };

/**
 * Fetches the version of the notifier - 'x.x.x.x'.
 * @returns {string} Notifier version.
 */
NotifierInterface.prototype.getVersion = function() { return "0.0.0.0" };

/**
 * Notifies with a error.
 * @param {string} str Error string.
 * @param {function} callback On done callback.
 */
NotifierInterface.prototype.sendError = function sendError(str, callback) { callback(); };

/**
 * Notifies with a success message.
 * @param {string} str Message string.
 * @param {number} time Time in seconds the execution of test took.
 * @param {function} callback On done callback.
 */
NotifierInterface.prototype.sendSuccess = function sendSuccess(str, time, callback) { callback(); };

module.exports = new NotifierInterface();
```