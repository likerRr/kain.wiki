`Cmd` instance provides access to input query.

## API

### `isEmpty()`

Returns true when query is empty (user didn't input anything).

***

### `is(commandName)`

Returns true if query matches the command name (start from beginning).

#### Arguments

`commandName` (_string | required_) - name of the registered command.

***

### `query`

Property represents a trimmed query followed by command name. If no command was found then it will store the whole query.

***