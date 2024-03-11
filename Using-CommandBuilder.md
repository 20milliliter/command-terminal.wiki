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