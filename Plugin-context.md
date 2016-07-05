Kain adds some additional methods to plugin context:

1. [`menu`](https://github.com/likerRr/kain/wiki/Menu)
2. [`commander`]()

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  // pluginContext.menu
  // pluginContext.commander
});
```

Follow to corresponding wiki page to get more info about them.