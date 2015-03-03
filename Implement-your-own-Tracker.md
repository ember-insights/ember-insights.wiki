### Using custom tracker

You can build your own tracker with custom behaviour by defining tracker factory:
```javascript
Insights.configure('alertTrackerExperiment', {
  trackerFactory: alertTrackerFactory
})/*...*/
```

### Implementing tracker factory

_Tracker factory_ is a function that returns `Tracker` object.
The easiest way to build  `Tracker` object is to extend it from `AbstractTracker` class and override its methods (check the example below to see what methods should be overriden).


### Importing `AbstractTracker`
If you are using ember-insights as ember-cli addon:
```javascript
import AbstractTracker from 'ember-insights/trackers/abstract-tracker';
```
If you are using ember-insights as bower package:
```javascript
var AbstractTracker = require('trackers/abstract-tracker')['default'];
```

### Example

This example shows how to implement simple tracker that outputs all messages using `alert` function:

```javascript
alertTrackerFactory = function() {
  var logger = function(label, params) {
    alert('[alertTracker].%@(%@)'.fmt(label, JSON.stringify(params)));
  };

  var Tracker = AbstractTracker.extend({
    getTracker: function() {
      return logger;
    },
    set: function(key, value) {
      logger('set', [key, value]);
    },
    send: function(fieldNameObj) {
      logger('send', [fieldNameObj]);
    },
    sendEvent: function(category, action, label, value) {
      logger('sendEvent', [category, action, label, value]);
    },
    trackPageView: function(path, fieldNameObj) {
      logger('trackPageView', ['pageview', path, fieldNameObj]);
    },
    applyAppFields: function() {
      logger('applyAppFields');
    }
  });
  return new Tracker();
};
```
