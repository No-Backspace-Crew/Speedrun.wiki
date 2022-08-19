Speedrun uses json called `srConfig` to set the context for a wiki page.  The configuration contains any templates, services, variables and functions to expose on a page.

# Adding configuration to a page
## Inline configuration
You can add inline configuration to a page by adding a `#srConfig` code block.

> 💡 **Note** If you include multiple `srConfig` configurations on the same page, they are overlayed in the order they appear on the page.

````
#copy {"stripComments":false}
```
#srConfig
{
  //configuration goes here
}
```
````

## Transcluded configuration
You can transclude configuration from another page by setting the `transclude` variable.
````
#copy {"stripComments":false}
```
#srConfig {"transclude" : "PageName"}
```
````

It supports transcluding multiple pages if you use array syntax

````
#copy {"stripComments":false}
```
#srConfig {"transclude" : ["S3Templates", "TeamConfiguration"]}
```
````

It supports transcluding pages and inline configuration too

````
#copy {"stripComments":false}
```
#srConfig {"transclude" : "TeamConfiguration"}
{
  //Page specific configuration
}
```
````