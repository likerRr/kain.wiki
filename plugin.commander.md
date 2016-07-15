`Commander` component is the one of interesting `Kain`'s features. It's like a router for SPA, but for `Hain`. Remember how it's boring to trim the query, parse it, split it to parts each time inside the [`search`](https://github.com/appetizermonster/hain/blob/master/docs/search-result.md) hook. Then with help of tons of `if`s you define what should be added to response. 

`Commander` tries to make these steps less complicated and allows you to focus on more important parts of your plugin.

The main principles are:
1. Register a command
2. Check if current search query meets your command

Simple example of how it looks like in action:

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  function startup() {
    pluginContext.commander.register('list');
  }

  // `cmd` here is the `Cmd` instance that matches registered command or empty command by default
  // ! take in mind that a `res` parameter is `Kain`'s response object !
  function search(cmd, res) {
    if (cmd.isEmpty()) {
      // nothing was input by user, query is empty (commander automatically trims it)
    }

    if (cmd.is('list')) {
      // 'list' command was input
      // `cmd.query` - represents the part of query that follows after the 'list ' (command name + whitespace)
      // e.g. query is 'list plugins', then the `cmd.query` will be 'plugins'
    }

    // if commander doesn't match any input the `cmd.query` property will represent full input query, like 
    // 'query' parameter in Hain's `search(query, res)`
  }

  return {startup, search};
});
```

## API

### `register(commandName, options)`

Register a command named `commandName` that can be referred in `search` hook as [`Cmd`](https://github.com/likerRr/kain/wiki/class.Cmd) instance.

#### Arguments

`commandName` (_string | required_) - name of command

`options` (_object | optional_) - set of options that define how to parse the command. **NOT IMPLEMENTED YET**

***