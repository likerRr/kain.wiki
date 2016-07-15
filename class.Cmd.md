`Cmd` instance provides access to input query.

## API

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