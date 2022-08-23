# Overview
Speedrun looks for code blocks wrapped with the ` ``` ` code fences on wikis to determine what to do.  Each wiki entry is made up of a template, optional service, optional entry variables and optional content.


# Annotated wiki entry format

````
#copy.raw {"stripComments":true}
``` //this is the start of the code fence
// This uses the template 'copy', a hardcoded service and defines variables specific to this wiki entry
#copy service=SweetMonkeyService {"variable1" : "value1", "bigUser" : "${user}.toUpperCase()"}
Hi there, ${bigUser} //this is the wiki content
``` //this is the end of the code fence
````