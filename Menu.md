Menu object allows you to define and draw `Menu`s in a simple and powerful way. `Menu`s are objects, wrapped by a `Menu` constructor and they give access to `MenuItem`s. You can define a menu in any place in you code, but it's recommended to make it inside `startup` hook or at the top of plugin function.

To define a `Menu` item call `addMenu` method with the following parameters:

**id** (_string_)
> a unique menu identifier. It's used to access specific menu

**menuName** (_string)
> the name of a menu. It will be displayed as the header of menu group. Should be unique within a menu

**itemsDefinition** (_array of objects_)
> array of items definitions, which will produce `Item`s objects. Full list of parameters you can find at the `Item` page

Lets see how it works on example:

```javascript
let kainBootstrap = require('./kain').bootstrap;

module.exports = kainBootstrap(pluginContext => {
  let menu = pluginContext.menu;

  function startup() {
    // define menu group Help and adds three items to it
    menu.addMenu('help', 'Help', [
      {
        id: 'install',
        title: 'type install to install a package'
      },
      {
        id: 'search',
        title: 'type search to find a package'
      },
      {
        id: 'list',
        title: 'type list to display all installed packages'
      }
    ]);    
  }

  function search() {
    // draw all the Help menu (three defined items)
    menu.getMenu('help').append();
  }

  return {startup, search};
});
```

Which will output:

[[https://github.com/likerRr/kain/blob/develop/docs/img/menu_append_all.png|alt=Menu append all image]]
