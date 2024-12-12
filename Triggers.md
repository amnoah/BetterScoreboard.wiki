# What is a Trigger?

A trigger is a piece of code that every scoreboard holds that determines whether a player is allowed to run a certain scoreboard. A trigger loads settings from a scoreboard's configuration and then checks players against those to see if they're allowed to use the scoreboard.

# Built-in Triggers

BetterScoreboard comes with the following triggers:

## Default Trigger

Trigger name: default

This trigger allows any player to run the scoreboard and has no associated configuration options.

Example:
```yml
trigger: default
```

## Permission Trigger

Trigger name: permission

Config options:
- permission - A permission node that players must have to use the scoreboard.

This trigger allows any player with the configured permission node to run the scoreboard.

Example:
```yml
trigger: permission
permission: "example.permission"
```

## World Whitelist

Trigger name: world_whitelist

Config options:
- worlds - A list of worlds that the player must be in to use the scoreboard.

This trigger allows any player inside one of the configured worlds to run the scoreboard.

Example:
```yml
trigger: world_whitelist
worlds:
  - "world"
  - "world_nether"
```

## World Blacklist

Trigger name: world_blacklist

Config options:
- worlds - A list of worlds that the player must be outside of to use the scoreboard.

This trigger allows any player outside of the configured worlds to run the scoreboard.

Example:
```yml
trigger: world_blacklist
worlds:
  - "world"
  - "world_nether"
```

## World Whitelist and Permission

Trigger name: world_whitelist_and_permission

Config options:
- permission - A permission node that players must have to use the scoreboard.
- worlds - A list of worlds that the player must be in to use the scoreboard.

This trigger allows any player who is inside of one of the configured worlds and who has the configured permission node to run the scoreboard.

Example:
```yml
trigger: world_whitelist_and_permission
permission: "example.permission"
worlds:
  - "world"
  - "world_nether"
```

## World Blacklist and Permission

Trigger name: world_blacklist_and_permission

Config options:
- permission - A permission node that players must have to use the scoreboard.
- worlds - A list of worlds that the player must be outside of to use the scoreboard.

This trigger allows any player who is outside of the configured worlds and who has the configured permission node to run the scoreboard.

Example:
```yml
trigger: world_blacklist_and_permission
permission: "example.permission"
worlds:
  - "world"
  - "world_nether"
```

# Creating Your Own Triggers

## Writing the Class

After adding BetterScoreboard as a dependency to your project, you will want to create a new class that extends the Trigger class.

This class will be required to have at least 2 functions.

### boolean canRun(Player player)

This function will return whether the player is allowed to run the scoreboard according to the trigger's determination. 

### void load(ConfigurationSection config)

This function will allow the trigger to grab all required configuration setting from a scoreboard's configuration. This section will already be in the correct scoreboard, so only grab required elements!

### (optional) clone()

If your Trigger has any mutable objects that should be copied into new instances that are not assigned via the load method, you must manually copy them inside of the clone method. This should not be an issue otherwise!

## Registering the Trigger

During the onLoad() stage of plugin loading, you will have to create an instance of your trigger and register it to BetterScoreboard's trigger map. This will also require a unique string that the trigger will be referenced to inside of BetterScoreboard's config.

You can register the trigger by using the TriggerManager.registerTrigger(String name, Trigger trigger) method.

Now your trigger will be accessible from BetterScoreboard's configuration by setting a scoreboard's trigger as the name you specified!

## Important Note:

Adding this Trigger will not make the user check if they can run the board on applicable events. To do that you must cycle through the DisplayUser objects and call .checkDisplays().