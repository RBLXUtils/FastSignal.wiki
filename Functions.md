### Creating a new signal is easy!

To create a signal, call `Signal.new()`! This will return you a Signal which can use some functions on.


### Signal functions

#### `:Connect(function(...)`

This will connect a function to the signal in question.

#### `:Wait()`

Will yield until the Signal has been fired, or until the Signal has been destroyed.

#### `:Fire(...)`

Fires all current connections to a Signal.

#### `:FireNoYield(...)`

`:FireNoYield()` is special and works similarly to `:Fire()`.

This function will fire all functions, unless one function is found, on which it yields. If a function yields, it will error out. This is not a problem with `:Fire()`.

This can be useful for "BeforeSave" type of stuff.


#### `:Destroy()`

Will destroy and "garbage collect" and disconnect all connections.

### Connection functions

#### `:Disconnect()`

Will disconnect a connection.

