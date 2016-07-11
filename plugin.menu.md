Menu component allows you to define and draw [`Menu`](https://github.com/likerRr/kain/wiki/class.Menu)s in a simple and powerful way. Menus are objects, wrapped by a [`Menu`](https://github.com/likerRr/kain/wiki/class.Menu) constructor and they give access to [`MenuItem`](https://github.com/likerRr/kain/wiki/class.MenuItem)s. You can define a menu in any place in you code, but it's recommended to make it inside `startup` hook or at the top of plugin function.

To define a menu call `addMenu` method with the following parameters:

`id` (_string_)
> a unique menu identifier. It's used to access specific menu

`menuName` (_string_)
> the name of a menu. It will be displayed as the header of menu group. Should be unique within a menu

`itemsDefinition` (_array[MenuItemScheme]_)
> array of items definitions, which will be wrapped by [`MenuItem`](https://github.com/likerRr/kain/wiki/class.MenuItem) constructor.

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

[[https://github.com/likerRr/kain/blob/master/docs/img/menu_append_all.png|alt=Menu append all image]]

## API

***

### `addMenu(key, name, items)`

Defines a menu with with items.

#### Arguments

`key` (_string | required_) - menu id

`name` (_string | optional_) string - menu name. In another words it's the name of group of items. If not specified, then items will be added to the default group (plugin name).

`items` (_array[MenuItemScheme] | optional_) - items objects definition. Item is just a wrapper for hain's response object. It consists of almost the same parameters.

#### Returns

Returns [`Menu`](https://github.com/likerRr/kain/wiki/class.Menu) instance.

#### Interfaces

```typescript
interface MenuItemScheme {
  id: number;
  title?: string = '';
  desc?: string = '';
  payload?: any;
  redirect?: string;
  onExecute?: OnExecuteCallback; // allows specify a callback function that will be called when user clicks/selects this menu item
  single?: boolean = false; // allows only one item to be shown in response
  icon:? string;
}

interface OnExecuteCallback {
 (): void;
}
```

***

### `getMenu(key)`

Returns added menu object by key

#### Arguments

`key` (_string | required_) - menu id

#### Returns

Returns [`Menu`](https://github.com/likerRr/kain/wiki/class.Menu) instance.

***

### `removeMenu(key)`

Removes menu by id from menu component.

#### Arguments

`key` (_string | required_) - menu id

#### Returns

Returns array of remaining [`Menu`](https://github.com/likerRr/kain/wiki/class.Menu) objects in menu component.

***

### `getMenuItem(executeId)`

Returns `MenuItem` instance by specified path

#### Arguments

`executeId` (_string | required_) - path `menuId.menuItemId` to menu item, that's in the menu. 

#### Returns

Returns [`MenuItem`](https://github.com/likerRr/kain/wiki/class.MenuItem) instance.

***