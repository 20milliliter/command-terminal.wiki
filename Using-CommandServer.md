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

### func run_command(command : String) -> void

This method runs the provided command, and takes appropriate action based on if it is valid or not.

This method is called by the `CommandTerminal` node automatically, but is also exposed if you wish to run a command from somewhere else.

## Using CommandBuilder

The `CommandBuilder` is an included builder for creating `ArgumentGraph`s, which are how the addon internally represents commands.

_**Note**: The naming here is very intentional. While always linear, command structures are not trees, but graphs, due to certain behaviors of branching. More on that in that section._

All of `CommandBuilder`'s methods are a part of one of three groups:

1. Arguments
2. Branching
3. Meta

For arguments, a method exists for each argument type which adds a new argument of that type to the command.
All argument types with examples are viewable on the [Arguments](https://github.com/20milliliter/command-terminal/wiki/Arguments) page.

Branching and meta methods will be described here.

### Branching

### Meta

## Commands in Chunks