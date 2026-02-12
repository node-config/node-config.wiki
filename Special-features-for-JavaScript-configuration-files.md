Files ending in ```.js``` and ```.cjs``` (as of `3.4.0`) are loaded and run as a CommonJS JavaScript module.  The module must export the configuration object. Some folks appreciate the ability to compute configurations, others feel it's not the right thing to do.  It's nice to live in a world with choice.  

JavaScript modules support the ability to have "deferred" and "raw" values.

Loading files as [ESM](https://nodejs.org/api/esm.html) is a work in progress. Top level async will not work, but as of 4.3.0 other cases may function properly. Full support is not anticipated until 5.0 at the earliest.

## Deferred values in JavaScript configuration files 

In the JavaScript modules you have the option to define a configuration value as a function whose resolution
will be deferred until the final merged configuration structure is built.

For example, you set up a default value for a "full name" that is calculated from "first name" and "last name" values which will be provided a config file which overrides the defaults. 


Example:

```javascript
// In default.js
// using defer functions is optional. See example and docs below.
module.exports = function ({defer} => ({
  firstName: undefined,
  lastName: undefined,
  fullName: defer(function() { // Using 'this'
    return this.firstName + ' ' + this.lastName;
  }),
  arrow: defer((config) => config.firstName + ' ' + config.lastName),
}); 
```

Then in `config/production.js`:

```javascript
module.exports = {
   firstName : "Jane",
   lastName: "Doe",
}
```

Because the resolution of `fullName` is deferred, it would resolve to refer to the overridden first and last name.

In addition to setting the `this` value of the function to the config option, it also receives two arguments: The config object is also available as the first argument, and the original, or parent, value of the current value is available as the second argument. This allows a defer function to reference it's own default value without creating an infinite loop. For example, perhaps in the `qa` environment you want to extend the "test" property which is defined as an array in `config/default.js`. Then you could use:

```javascript
// in config/default.js
module.exports = {
  "test": [ "a_string" ],
}

// in config/qa.js

// Extend the parent's array
module.exports = ({defer} => ({
  test: defer((config, original) => original.concat('boom'))
});
```

The use of [ECMAScript 5 getters](http://javascriptplayground.com/blog/2013/12/es5-getters-setters/) in JavaScript configurations is not supported.  Using deferred configuration values is the recommended alternative.

## Using process.stdout and other objects in JavaScript config files

There may be instances where you would like to place a complex object like `process.stdout` into your configuration file, e.g. logging configuration. But node-config achieves its useful functionality by modifying the config object prototypes then making them immutable - not ideal for `process.stdout`! But you can still achieve the goal by using the `raw` functionality like so:
```javascript
const raw = require('config/raw').raw;

module.exports = {
  logOutputStream: raw(process.stdout)
};
```

## Promises and async functions

defer() now accepts async functions. 

**Note** you'll need to call `Util.resolveAsyncConfigs()` before the first call to `config.get()` in order to ensure the promises are resolved, because the config object becomes immutable at that time. 

## Including other files

If you'd like to include values from another file in JavaScript, no special syntax is required--the full features of Node.js are already available!

```javascript
config = {
      // Load credit configs externally
    credit: JSON.parse(fs.readFileSync('./currentCreditPolicy.json'))
}