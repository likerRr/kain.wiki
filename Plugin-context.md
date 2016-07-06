Kain adds some additional methods to plugin context:

1. [`menu`](https://github.com/likerRr/kain/wiki/component.menu)
2. [`commander`](https://github.com/likerRr/kain/wiki/component.commander)

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  // pluginContext.menu
  // pluginContext.commander
});
```

Follow to corresponding wiki page to get more info about them.