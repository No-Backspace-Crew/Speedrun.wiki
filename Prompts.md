# Overview
To prompt for an input, surround the prompt with tildes `~~~What is your name?~~~`. This will prompt the user with "What is your name?" and replace the prompt with what they enter.  Prompts can be in a wiki entry and in a template.

## Example
This:

````
#copy.raw.noPrompts
```
#copy
//this will prompt you for your name, then copy your name to the clipboard
Hello ~~~What is your name?~~~
```
````
Produces this:

```
#copy
//this will prompt you for your name, then copy your name to the clipboard
Hello ~~~What is your name?~~~
```

# Assigning a prompt to a variable
To assign a prompt to a variable that you can reference, prefix the prompt name with `variableName=`.  For example `~~~name=What is your name?~~~`.


## Example
Click the code tab to see the underlying code.

```
#copy
//this will prompt you for your name, then copy your name to the clipboard
Hello ~~~What is your name?~~~
```