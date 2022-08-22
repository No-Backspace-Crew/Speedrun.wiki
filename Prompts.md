# Overview
To prompt for an input, surround the prompt with tildes `~~~What is your name?~~~`. This will prompt the user with `What is your name?` and replace the prompt with what they enter.  Prompts can be in a wiki entry and in a template.

## Example
This:

````
#copy.raw.noPrompts
```
#copy
Hello ~~~What is your name?~~~
```
````
Produces this, which will prompt you for your name, then copy your name to the clipboard:

```
#copy
Hello ~~~What is your name?~~~
```

# Assigning a prompt to a variable
You can optionally assign a prompt to a variable. To do this, prefix the prompt name with `variableName=`.  For example `~~~name=What is your name?~~~`, will replace the prompt with what you enter and set the variable `name` to it.  It does some hoisting on the variable so it can be used before (or after) it is defined.

## Example

This:

````
#copy.raw.noPrompts
```
#copy
If I wanted to get your attention I'd say ${name.toUpperCase()}!!!!
Otherwise I'd simply call you ~~~name=What is your name?~~~
```
````

Produces this, which will prompt you for your name, assign it to a variable and make it uppercase:

```
#copy
If I wanted to get your attention I'd say ${name.toUpperCase()}!!!!
Otherwise I'd simply call you ~~~name=What is your name?~~~
```

# Prompt Options
To change the prompt type, set default values, transforms and other options enter json after the prompt name.  `~~~What is your name? {"default":"${user}"}~~~`

```
## suppress
If set to `true`, it will replace the prompt with an empty string instead of the value the user entered.  If it is on a line of its own, it will omit the line from the output.
|default|valid values
|---|---
|false|true\|false
```