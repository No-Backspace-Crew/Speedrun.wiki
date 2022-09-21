# Overview
Speedrun wires up code blocks wrapped with [code fences](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks#fenced-code-blocks) (` ``` `) on wikis.  Each wiki entry is made up of a template, optional service, optional entry variables and optional content.


# Annotated wiki entry format

````
#copy.raw {"stripComments":true}
``` //this is the start of the code fence
// This is the header, it uses the template 'copy', a hardcoded service
// and defines variables specific to this wiki entry
#template service=MyService {"variable1" : "value1", "bigUser" : "${user.toUpperCase()}"}
Hi there, ${bigUser} //this is the wiki content
``` //this is the end of the code fence
````

# The template name (required)
The template name is on the first new line and is prefixed by a #.  In the example below the template is the `copy` template.

````
#copy.raw {"stripComments":true}
```
#copy //must be on a new line from the ```
Some content to copy
```
````

# The service name (optional)
The service name is optional.  It is used to hardcode a wiki entry to a specific service so only the region dropdown changes the context. This is rarely necessary and can be a source of confusion.  If the wiki entry doesn't match the service in the toolbar, a 📌 is shown after the service name when you hover over the do it button. The service name is prefixed by ` service=` and matches the service name in your config, there should be no spaces in the name. In the annotated wiki entry format above, this is set to: `service=MyService`


# The wiki entry variables (optional)
The variables section is [json5](https://json5.org) content that defines the [[variables|Variables]] for this specific wiki entry.  In the annotated wiki entry format above, this is set to: `{"variable1" : "value1", "bigUser" : "${user.toUpperCase()}"}`


# The content (optional)
The content appears after the header.  It can contain [[prompts|Prompts]] and [[JavaScript|Using-JavaScript]].  In the annotated wiki entry format above, this is set to: `Hi there, ${bigUser} //this is the wiki content`

# Comments
## Trailing comments
At least one character of whitespace followed by `//` followed by the comment at the end of a line is a trailing comment.  Just the whitespace and comment are removed from the output.

```
#copy
{
   "This" : "is",
   "Some" : "json" //this is a trailing comment that will be removed
}
```

## Whole line comments
Any line that is optional whitespace followed by `//` followed by the comment is a whole line comment.  The whole line is removed.

```
#copy
//This is whole line comment and will be removed
  //This is also a whole line comment and will be removed
This is not a comment
```

## Escaping comments
Use the html code `&#47;` instead of a `/` so it will not be processed.
```
#copy
/&#47One slash is escaped so it is not a comment
```


## Leaving comments in the output
Set the variable `"stripComments":false`

```
#copy {"stripComments":false}
//This comment will be left in
```
