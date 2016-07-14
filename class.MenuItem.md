Menu item provides a wrapper for [response object](https://github.com/likerRr/kain/wiki/object.Response) and gives ability to add on execution function and other useful methods. This is an easiest way of bootstrapping the response. You can get access to menu item through the [menu](https://github.com/likerRr/kain/wiki/plugin.menu) component.

## API

***

### `setPayload(payload)`

Sets a payload for the menu item. Since it's preferred to define a menu outside of [`search`](https://github.com/appetizermonster/hain/blob/master/docs/search-result.md) method, you need a way to set a payload dynamically and the `setPayload` is the best choice.

#### Arguments

`payload` (_any | optional_) - any payload which will be accessed through the `payload` property of the menu item.

#### Returns

Self.

***

### `execute()`

Calls a function defined in `onExecute` property of items constructor. Refer [`addItem`](https://github.com/likerRr/kain/wiki/class.Menu) for the definition. It's a great method which may be called in [`execute`](https://github.com/appetizermonster/hain/blob/master/docs/plugin-skeleton.md) hook, e.g:

```javascript
function execute(id, payload) {
  // find menu item by id
  let menuItem = menu.getMenuItem(id);

  // if menu item is found, then calls it's execution expression
  if (menuItem) {
    return menuItem.execute();
  }
}
```

This way `Menu` and `MenuItem`s help you to define responses in a single place (e.g. `startup` hook) and have access to them within `search` and `execute` hooks through `Menu`s API.