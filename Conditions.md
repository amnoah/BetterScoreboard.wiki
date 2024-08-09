# What is a Condition?

A condition is a way of putting certain text if a placeholder is a certain value.

Not all placeholders are user friendly (like `world_nether` as an output of %world% or `CREATIVE` as an output of %gamemode%), so you can display friendlier text in place of these when applicable (like `Nether` and `Creative`).

# Conditions Config

## Creating

### Registering

To create a new Condition, we need to add it as a node to the conditions node.

### Creating Example

Example of how to create a new condition:
```yml
conditions:
  newcondition:
```

## Essential Condition Options

Next, we have to add the following to the condition:

### mode

This determines how the scoreboard will deal with the criteria. Currently there are two mode options, "AND" and "OR".

If the mode is set to "AND", all criteria must be true for the true message to be returned by the condition. If the mode is set to "OR", only one criteria must be true for the true message to be returned by the condition.

If no mode is specified, it will be assumed to be in "AND" mode. 

### true

This is the message that should be displayed by the placeholder if it is determined that the player meets the criteria. This can include placeholders and color codes.

You can reference other conditional placeholders in here too!

### false

This is the message that should be displayed by the placeholder if it is determined that the player does not meet the criteria. This can include placeholders and color codes.

You can reference other conditional placeholders in here too!

### criteria

This is a list of strings that should be used to determine whether the player qualifies for this condition. It should be composed of three parts: `leftPlaceholder conditionCheck rightText`

The left placeholder should be a placeholder.

For more information on condition checks, please check [here](https://github.com/amnoah/BetterScoreboard/wiki/Conditions#condition-checks).

The right text can include placeholders, static text, or be completely empty.

Alternatively, if you would like to check for a permission you could just write `permission:node` in the criteria (replacing node with your specific node).

## Essential Condition Options Example
```yml
conditions:
  newcondition:
    mode: OR
    true: "&aYou are not in the overworld!"
    false: "&aYou are in the overworld!"
    criteria:
      - "%world% -| nether"
      - "%world% -| end"
```


# Condition Checks

These are comparators that can be used inside of a criteria to check whether it is true or false. Here are the current condition checks:

## Numeric Operations

These require the placeholders on both side of the condition check to be number values. They will be parsed as doubles.

### >

Returns true if the left value is larger than the right value.

### >=

Returns true if the left value is larger than or equal to the right value.

### <

Returns true if the left value is smaller than the right value.

### <=

Returns true if the left value is smaller than or equal to the right value.

## String Operations

### =

Returns true if both pieces of text are the same (ignoring case).

### ==

Returns true if both pieces of text are the same (considering case).

### !=

Returns true if the pieces of text are different (ignoring case).

### !==

Returns true if the pieces of text are different (considering case).

### |-

Returns true if the left text starts with the right text (ignoring case).

### ||-

Returns true if the left text starts with the right text (considering case).

### -|

Returns true if the left text ends with the right text (ignoring case).

### -||

Returns true if the left text ends with the right text (considering case).

### $

Returns true if the left text contains the right text (ignoring case).

### $$

Returns true if the left text contains the right text (considering case).

# Using Condition Placeholders

To use a condition placeholders, input `%condition:name%` with name replaced by your condition's name.

We could use the condition shown earlier by using `%condition:newcondition%`.
