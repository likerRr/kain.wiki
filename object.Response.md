Kain' Response object provides extended API to Hain's [Response](https://github.com/appetizermonster/hain/blob/master/docs/response.md) object.

In addition to existing `add`, `remove` methods Kain adds more flexibility to response control.

## API

***

### `add(result)`
### `add(results)`

Hooks default Hain' `add` and make internal calls to it. Under the hood Kain's `add` method stores response objects and have access to them.

#### Arguments

`result` (_SearchResult | required_)
`results` (_SearchResult[] | required_) - [SearchResult](https://github.com/appetizermonster/hain/blob/master/docs/search-result.md) objects

#### Returns

See [SearchResult](https://github.com/appetizermonster/hain/blob/master/docs/search-result.md)

***

### `addList(results, onAddFinishedCallback)`

Allows to draw big lists smoothly. There is a significant delay when Hain is trying to draw list of 50+ more items (it also blocks the UI for amount a time). `addList` method adds search results with a little delay (about 20ms) that visually almost insensible.

#### Arguments

`results` (_SearchResult[] | required_) - [SearchResult](https://github.com/appetizermonster/hain/blob/master/docs/search-result.md) objects
`onAddFinishedCallback(item: SearchResult, index: number)` (_Function | required_) - function that calls every time when a single result is added to the response. Function accepts response object and it's index as arguments.

***

### `startLoader(title, desc)`

Adds a loader indicator to the response. It prevents further calls to `add` method, until `stopLoader()` is called. It's simply a syntactic sugar for:

```javascript
response.add({
  id: '__loader',
  title: title,
  description: desc,
  icon: '#fa fa-spinner fa-spin'
});
```

#### Arguments

`title` (_string: 'Loading...' | optional_) - A title of the loader
`desc` (_string: '' | optional_) - A description of the loader

***

### `stopLoader()`

Removes loader indicator added by `startLoader()` and allows further calls to `add` method.

***

### `error(message, icon)`

Adds error result to the response. It prevents further calls to `add` method, until all results are cleared or `capture` method is called.

#### Arguments

`message` (_string | required_) - An erorr title message
`icon` (_string: 'fa-exclamation-circle' | optional_) - An icon that is displayed at the left from the message

***

### `isExists(id)`

Checks if search result with provided id is already added to the response.

#### Arguments

`id` (_any | required_) - Id of the search result

#### Returns

(_boolean_) Returns `true` if the result is already added to the response. Returns `false` otherwise.

***

### `remove(id)`

Hooks Hain's `remove` method and looks for the results in the internal tracked search results.

#### Arguments

`id` (_number | required_) - Id of search result

#### Returns

See [Response](https://github.com/appetizermonster/hain/blob/master/docs/response.md)

***

### `clear()`

Removes all the search results from the response.

***

### `getIds()`

Gets access to all the currently added search results to the response.

#### Return

(_number[]_) Returns ids of added search results

***

### `capture()`

Tells to response object that results adding is allowed. All added to response results (through `add` or `addList`) will appear in the response.


***

### `prevent()`

Tells to response object that results adding **isn't** allowed. All added to response results (through `add` or `addList`) will **not** appear in the response. Simply saying it blocks any adding to response. It's usefull when you have pending xhr request that shouldn't be shown in the response.