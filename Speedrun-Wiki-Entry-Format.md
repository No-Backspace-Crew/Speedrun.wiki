# Overview
Speedrun wires up code blocks wrapped with code fences (` ``` `) on wikis.  Each wiki entry is made up of a template, optional service, optional entry variables and optional content.


# Annotated wiki entry format

````
#copy.raw {"stripComments":true}
``` //this is the start of the code fence
// This uses the template 'copy', a hardcoded service and defines variables specific to this wiki entry
#template service=MyService {"variable1" : "value1", "bigUser" : "${user}.toUpperCase()"}
Hi there, ${bigUser} //this is the wiki content
``` //this is the end of the code fence
````

# The template name
The template name is on the first new line and is prefixed by a #.

````
#copy.raw {"stripComments":true}
```
#copy //must be on a new line from the ```
Some content to copy
```
````