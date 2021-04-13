### Creating a new signal is easy!

To create a signal, call `Signal.new()`! This will return you a Signal which can use some functions on.


### Signal functions

#### `:Connect(function(...)`

This will connect a function to the signal in question.

#### `:Wait()`

Will yield until the Signal has been fired, <strikethrough> or until the Signal has been destroyed. </strikethrough>

#### `:Fire(...)`

Fires all current connections to a Signal.

#### `:Destroy()`

Will destroy and "garbage collect" and disconnect all connections.

### Connection functions

#### `:Disconnect()`

Will disconnect a connection.

