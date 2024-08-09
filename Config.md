# Settings

## date-format

This is the date format that should be used by the %date% placeholder.

More information about it is available [here](https://github.com/amnoah/BetterScoreboard/wiki/Placeholders#date).

# Scoreboards

## Creating

### Registering

To create a new Scoreboard, we need to add it as a node to the scoreboards node.

### Creating Example

Example of how to create a new scoreboard:
```yml
scoreboards:
  newboard:
```

## Essential Scoreboard Options

Next, we have to add the following to the scoreboard:

### weight

This represents how important the board is. If a player qualifies for 2 boards, one with a weigh of 10 and the other with a weight of 11, the board with a weight of 11 will be shown as it is more important.

This is an integer value.

### hide-numbers

This option decides whether or not numbers should be hidden from the side of the scoreboard.

This is a boolean value.

### trigger

For more information on how to use Triggers please check the [Trigger wiki page](https://github.com/amnoah/BetterScoreboard/wiki/Triggers).

### Essential Scoreboard Options Example

```yml
scoreboards:
  newboard:
    weight: 10
    hide-numbers: true
    trigger: permission
    permission: "example.permission"
```

# Title/Lines

## Adding a Title Animation

Next, add a node called title to the scoreboard. The following are options for the title.

### random

This option decides whether animation lines should be randomly chosen. If false, they will proceed sequentially.

This is a boolean value.

### animation-speed

This value represents how many ticks should pass between animation lines being switched. Set to -1 to disable. Remember that there are 20 ticks in a second.

This is an integer value.

### animation

This is a list of strings that should be displayed as the title.

These can include [placeholders](https://github.com/amnoah/BetterScoreboard/wiki/Placeholders) to substitute applicable text into the message.

### Adding a Title Animation Example

```yml
scoreboards:
  newboard:
    weight: 10
    hide-numbers: true
    trigger: permission
    permission: "example.permission"

    title:
      random: false
      animation-speed: 100
      animation:
        - "&1This is a title!"
        - "&9This is a title!"
```

## Adding Line Animations

For every line you want to add, you must have a section titled line#. This can be up to 15 (line1 to line15) and must increase sequentially. 

A non-sequential jump will result in lines not being read. (Example: lin1, line2, line4 will result in only line1 and line2 being read).

The following are the options for each line:

### random

This option decides whether animation lines should be randomly chosen. If false, they will proceed sequentially.

This is a boolean value.

### animation-speed

This value represents how many ticks should pass between animation lines being switched. Set to -1 to disable. Remember that there are 20 ticks in a second.

This is an integer value.

### animation

This is a list of strings that should be displayed as the line.

These can include [placeholders](https://github.com/amnoah/BetterScoreboard/wiki/Placeholders) to substitute applicable text into the message.

### Adding Line Animations Example

```yml
scoreboards:
  newboard:
    weight: 10
    hide-numbers: true
    trigger: permission
    permission: "example.permission"

    title:
      random: false
      animation-speed: 100
      animation:
        - "&1This is a title!"
        - "&9This is a title!"

    line1:
      random: false
      animation-speed: -1
      animation:
        - "&1Welcome %displayname%."

    line2:
      random: true
      animation-speed: 2000
      animation:
        - "&cThis line updates every &4100 &cseconds."
        - "&4This line updates every &c100 &4seconds."

    line3:
      random: false
      animation-speed: 10
      animation:
        - "&cLine3"
        - "&bLine3"

    line4:
      random: true
      animation-speed: 100
      animation:
        - "&c&lThis line randomly selects,"
        - "&b&lWhich is extremely cool,"
        - "&a&lDont you agree?"

    line5:
      random: false
      animation-speed: 100
      animation:
        - "&1And your ping is %ping%."
```