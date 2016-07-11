To start use Kain you should put plugin's function as argument to `bootstrap` method, exported by Kain:

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  function startup() {}

  //...

  return {startup};
});
```

After that Kain will automatically patch some of hooks such `search` and will add additional objects to [`pluginContext`](https://github.com/likerRr/kain/wiki/Plugin-context).