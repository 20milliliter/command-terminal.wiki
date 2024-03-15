The following is a list of all Argument types, with examples for each illustrating their intended use.

## Literal

A Literal Argument is an argument represented by a String literal.

### Examples
```gdscript
# time set day
CommandBuilder.new()
    .Literal("time").Literal("set").Literal("day").Callback(set_time_day)
.Build()
```
```gdscript
# server players list
CommandBuilder.new()
    .Literal("server").Literal("players").Literal("list").Callback(print_player_list)
.Build()
```
```gdscript
# ui videoplayer (play|stop|loop)
CommandBuilder.new()
    .Literal("ui").Literal("videoplayer")
        .Branch()
            # Callback just wants a callable.
            .Literal("play").Callback(video_player.play)
        .NextBranch()
            # Could be literally anything
            .Literal("stop").Callback(video_player.stop)
        .NextBranch()\
            # Go ahead, do this. Who am I, the feds?
            .Literal("loop").Callback(func() -> void: video_player.loop = !video_player.loop)
        .EndBranch()
.Build()
```

## Key

A Key Argument is an argument that can be one of a set of String keys.
The set of possible keys is retrieved from a Callable, provided on initialization.

_**Note:** The set of possible keys is not fixed, the Callable may provide any set/subset arbitrarily._

### Examples
```gdscript
# time weekday set <day>
CommandBuilder.new()
    .Literal("time").Literal("weekday").Literal("set").Key("day", get_weekday_names).Callback(set_weekday)
.Build()
```
```gdscript
# object <object_name> destroy
CommandBuilder.new()
    .Literal("object")
    .Key("object_name", get_objects_in_scene) # Even if the objects in the scene changes, 
                                              # this list will always be updated by repeatedly calling get_objects_in_scene()
    .Literal("destroy").Callback(destroy_scene_object)
.Build()
```
```gdscript
# server players <player_name> (kick|ban)
CommandBuilder.new()
    .Literal("server").Literal("players")
    .Key("player_name", get_player_names) # Same here. If get_player_names() doesn't return a player because they quit,
                                          # the terminal will mirror that update.
        .Branch()
            .Literal("kick").Callback(kick_player)
        .NextBranch()
            .Literal("ban").Callback(ban_player)
        .EndBranch()
.Build()
```

## Validated

A ValidatedArgument is an argument that is associated with a Callable to determine if a given input is valid.
It's primary use-case is for numerical arguments.

### Examples
```gdscript
# set lifeCount <lives>
CommandBuilder.new().Literal("set").Literal("lifeCount")
    .Validated("lives", is_valid_integer_positive)
    .Callback(set_player_life_count)
.Build()
```
```gdscript
# mp round length <seconds>
CommandBuilder.new().Literal("mp").Literal("round").Literal("length")
    .Validated("seconds", is_valid_float_positive, 60.0) # An optional default value may be provided
    .Callback(set_multiplayer_round_length)
.Build()
```
```gdscript
# teleport <x-position> <y-position> <z-position> 
CommandBuilder.new().Literal("teleport")
    .Validated("x-position", is_valid_float, 0) 
    .Validated("y-position", is_valid_float, 0) 
    .Validated("z-position", is_valid_float, 0)
    .Callback(set_player_position)
.Build()
```

## Variadic

A VariadicArgument is an argument that represents the command accepting any number of extra arguments at it's end.

### Examples

```gdscript
# chat say ...
CommandBuilder.new()
    .Literal("chat").Literal("say").Variadic()
.Build()
```