### Setup Google Analytics snippet

The same snippet as you can grab from Google Analytics management console.

```html
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','_ga');

  ga('create', 'UA-XXXX-Y', 'auto', {
    'name': 'customTracker', 'cookieDomain': 'none'
  });
</script>
```

### Configuring Google Analytics Tracker

The `factory` function builds a tracker with default options such as `ga` tracker object and so on.

```javascript
EmberInsights.configure({
  trackerFactory: EmberInsights.GoogleTracker.factory
});
```

Set custom tracker object and tracker name using `with/1` helper.

```javascript
EmberInsights.configure({
  trackerFactory: EmberInsights.GoogleTracker.with({
    // Sets custom tracker name.
    name: 'customTracker',
    // Sets custom tracker object (available options are 'string' or 'function'), uses a 'ga' object by default.
    trackerFun: '_ga',
    // Defines how to track transitions (available options are 'pageview', 'event'), uses a 'pageview' by default.
    trackTransitionsAs: 'event',
    // Sets application specific fields.
    fields: { appName: 'appName', appId: 'appId', appVersion: 'appVersion' }
  })
});
```
