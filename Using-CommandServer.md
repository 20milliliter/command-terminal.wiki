This page outlines what the `CommandServer` is and how to interact with it.

## The CommandServer

The `CommandServer` is an autoload singleton automatically created by the addon when enabled.

It is responsible for all interface between the addon and the rest of the codebase.

_**Note:** Eventually, the addon will support the option of not using an autoload singleton._

The `CommandServer` has two main methods.

### func register_command(command_graph : ArgumentGraph) -> void

This method registers a new command to the server. Every command must be registered to be able to be ran. Commands cannot be unregistered once registered. 

Its only argument is an `ArgumentGraph`. `ArgumentGraph`s are how the addon represents commands internally; They are not to be made directly. Instead, use the `CommandBuilder`.
All of your command registrations should look like this:
```gdscript
func _ready() -> void:
    CommandServer.register_command(
        CommandBuilder.new()
            #... your command ...
        .Build()
    )
```

More information on using the `CommandBuilder` can be found on the [CommandBuilder](https://github.com/20milliliter/command-terminal/wiki/Using-CommandBuilder) page.

### func run_command(command : String) -> void

This method runs the provided command, and takes appropriate action based on if it is valid or not.

This method is called by the `CommandTerminal` node automatically, but is also exposed if you wish to run a command from somewhere else.