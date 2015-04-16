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

This example shows how to implement a simple tracker that outputs all messages using `alert` function:

```javascript
/* global Ember, alert */
import AbstractTracker from 'ember-insights/trackers/abstract-tracker';

function logger(label, ...params) {
  let message = Ember.String.fmt('AlertTracker.%@(%@)', label, params);
  alert(message);
}

class AlertTracker extends AbstractTracker {
  set(key, value) {
    logger('set', key, value);
  }
  send(fieldNameObj) {
    logger('send', fieldNameObj);
  }
  sendEvent(category, action, label, value) {
    logger('sendEvent', category, action, label, value);
  }
  trackPageView(path, fieldNameObj) {
    logger('trackPageView', 'pageview', path, fieldNameObj);
  }
}
export default {
  factory: () => new AlertTracker()
};
```
