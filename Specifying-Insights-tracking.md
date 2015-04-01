An `insights` property specifies what exactly should be tracked and what kind of things should be ignored at all.

##### 1. Capture all transitions between application routes.

```javascript
  insights: {
    ALL_TRANSITIONS: true
  }
```
##### 1.1 Except capturing of particular transitions.

Capturing of transitions to 'main.record(.index)', 'outer(.index)'
routes will be excluded.

```javascript
  insights: {
    ALL_TRANSITIONS: { except: ['main.record', 'outer'] }
  }
```

##### 1.2 Definition of particular transitions.

Capture just only transitions to 'index', 'outer.inner.nested(.index)' routes.

```javascript
  insights: {
    TRANSITIONS: ['index', 'outer.inner.nested']
  }
```

Capture just only transitions to 'outer(.index|.inner(.index))' routes.

```javascript
  insights: {
    MAP: {
      outer: {
        // ...
        inner: {
        // ...
        }
      }
    }
  }
```

##### 2 Capture all application actions.

```javascript
  insights: {
    ALL_ACTIONS: true
  }
```

##### 2.1 Except capturing of particural actions.

Capturing of actions such as 'actionOne' and 'actionTwo' will be skipped.

```javascript
  insights: {
    ALL_ACTIONS: { except: ['actionOne', 'actionTwo'] }
  }
```

##### 2.2 Definition of particular actions.

Capture just only action such as 'action'.

```javascript
  insights: {
    ACTIONS: ['testAction1']
  }
```

Capture just only action such as 'actionOne' which is occurred for 'outer(.index)' route.

```javascript
  insights: {
    MAP: {
      outer: { ACTIONS: ['actionOne'] }
    }
  }
```

Capture just only action such as 'actionOne' which is occurred for 'outer(.index)' route with capturing of transition to 'outer(.index)' route.

```javascript
  insights: {
    MAP: {
      outer: { ACTIONS: ['TRANSITION','actionOne'] }
    }
  }
```

#### Example: Insights Mapping

```javascript
.track({
  insights: {
    ALL_TRANSITIONS: {
      except: ['index', 'main.record', 'outer', 'outer.inner', 'outer.inner.nested']
    }
  }
}).track({
  insights: {
    TRANSITIONS: ['index', 'outer.inner.nested'],
    ACTIONS: ['a1'],
    MAP: {
      outer: {
        ACTIONS: ['TRANSITION', 'a2'],
        inner: {
          ACTIONS: ['TRANSITION', 'a2', 'a3']
        }
      }
    }
  }
});
```

### Custom handler `dispatch/3`

Each `insights` definition could provide its own `dispatch`er function and overwrite default `dispatch`er. The `dispatch/3` enables you
to submit a custom insight other that sends by default in context of specific `track/1` definition.

```javascript
}).track({
  insights: { /*specific part of application that should(not) be tracked */ },
  dispatch: function(type, context, tracker) {
    tracker.sendEvent(/*specific event*/);
    tracker.sendEvent(/*specific event*/);
  }
}).track({
  insights: { /*specific part of application that should(not) be tracked */ }
});
```
