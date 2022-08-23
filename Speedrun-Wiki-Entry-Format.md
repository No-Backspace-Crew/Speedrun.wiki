# Overview
Speedrun looks for code blocks wrapped with the ` ``` ` code fences on wikis to determine what to do.  Each wiki entry is made up of a template, optional service, optional entry variables and optional content.

````
#copy.raw {"stripComments":true}
``` //this is the start of the code fence
#copy service=SweetMonkeyService {"variable1" : "value1", "uppercaseUserName" : "${user}.toUpperCase()"}
//this uses the copy template, hardcoded to use the SweetMonkeyService and has two variables defined
Hi there, ${uppercaseUserName}
//this is the wiki content
``` //this is the end of the code fence
````