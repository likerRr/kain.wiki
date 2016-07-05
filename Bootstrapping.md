## Bootstrapping

To start use Kain you should put plugin's function as argument to `bootstrap` method, exported by Kain:

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  function startup() {}

  //...

  return {startup};
});
```