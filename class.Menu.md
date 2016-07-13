Menu instance provides access and manipulation with its items. You can get menu instance from [menu component](https://github.com/likerRr/kain/wiki/plugin.menu).

## API

***

### `append(exclude, ...onlyItems)`
### `append(...onlyItems)`
### `append()`

Appends menu items (every or some) to the [response](https://github.com/likerRr/kain/wiki/object.Response). See `addItem` method definition to know how to add menu items.

#### Arguments

`exclude` (_boolean | optional_) - if true, will exclude listed in `onlyItems` items and appends all the rest.
`onlyItems` (_string[] | optional_)
`onlyItems` (_string, ...string | optional_) - items' ids to add to [response](https://github.com/likerRr/kain/wiki/object.Response).

If no arguments were provided then all the items will be added to [response](https://github.com/likerRr/kain/wiki/object.Response).

#### Returns

Self.

***

### `remove(...onlyItems)`
### `remove()`

Removes menu items (all or some) from the response.

#### Arguments

`onlyItems` (_string[] | optional_)
`onlyItems` (_string, ...string | optional_) - items' ids to remove from [response](https://github.com/likerRr/kain/wiki/object.Response).

If no arguments were provided then all the items will be removed from [response](https://github.com/likerRr/kain/wiki/object.Response).

#### Returns

Self.

***

### `addItem(data)`

Adds a menu item that can be rendered letter with help of `append` method.

#### Arguments

`data` (_ItemScheme | required_)

If no arguments were provided then all the items will be removed from [response](https://github.com/likerRr/kain/wiki/object.Response).

#### Returns

Instance of added [item](https://github.com/likerRr/kain/wiki/class.MenuItem).

#### Interfaces

```javascript
interface ItemScheme {
  id: any; // item's id is used with such methods like `append`, `remove`, etc. It
  title?: string = '';
  desc?: string = '';
  onExecute?: Function;
  payload?: any;
  redirect?: string;
  single?: boolean = false; // allows only one item be placed in response
  icon?: string = '';
}
```

***

### `getItem(id)`

Returns a [menu item](https://github.com/likerRr/kain/wiki/class.MenuItem) by given id.

#### Arguments

`id` (_number | required_)

#### Returns

Instance of found [menu item](https://github.com/likerRr/kain/wiki/class.MenuItem) or undefined.

***

### `getItems()`

The same as `getItem`, but returns all the items in the menu.

#### Returns

All the [menu items](https://github.com/likerRr/kain/wiki/class.MenuItem) instances in the menu.

