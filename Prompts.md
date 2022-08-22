# Overview
To prompt for an input, surround the prompt with tildes `~~~What is your name?~~~`. This will prompt the user with "What is your name?" and replace the prompt with what they enter.  Prompts can be in a wiki entry and in a template.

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
To assign a prompt to a variable that you can reference, prefix the prompt name with `variableName=`.  For example `~~~name=What is your name?~~~`.  It does some hoisting on the variable when it is evaluated so it can be used before (or after) it is defined.

## Example

This:

````
#copy.raw.noPrompts
```
#copy
If I wanted to get your attention I'd say '${name.toUpperCase()}!!!!'
Otherwise I'd simply call you ~~~name=What is your name?~~~
```
````

Produces this, which will prompt you for your name, assign it to a variable and make it uppercase:

```
#copy
If I wanted to get your attention I'd say '${name.toUpperCase()}!!!!'
Otherwise I'd simply call you ~~~name=What is your name?~~~
```