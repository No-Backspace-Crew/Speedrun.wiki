Speedrun uses json called `srConfig` to set the context for a wiki page.  The configuration contains any templates, services, variables and functions to expose on a page.

# Annotated srConfig Specification
````
```
#copy.raw {"stripComments": true}
#srConfig
{
  "role" : "ReadOnly", //this is a global variable, it is available to all templates, services and wiki entries.
                       //"role" must be defined at some level to use federate or copy.withCredentials
  "templates" : {
    "AnnotatedCopy" : { //the template name
        "type" : "copy", //one of copy, federate, link, download
        "value" : "${header}${content}", //value of the template, here it will append the header with wiki content.
        "header" : "What follows was copied by ${user}:\n"  //template variable, it is defined whenever using the AnnotatedCopy template
    }
    //additional templates go here
  },
  "services" : {
    "SweetMonkeyService" : { //will add a service to the dropdown called Sweet Monkey Service
       "account" : "123456789012", //default aws account for all regions in the Sweet Monkey Service
                                   //"account" must be defined at some level to use federate or copy.withCredentials
       "serviceShortName" : "SMS", //service variable, it is defined whenever you are using the Sweet Monkey Service
       "logGroup": "/lambda/sweetmonkeyservice-${region}",
       "regions: { //shows up in the region dropdown, if there are no regions, there is no region dropdown
         "us-east-1" : { //aws region or partition this config is for, shows up in the region dropdown
            "account" : "234567890123", //region specific aws account for the Sweet Monkey Service in us-east-1
            "logGroup": "/lambda/sweetmonkeyservice" //override the service variable to not include -${region}
         },
         "us-west-2" : {} //this adds us-west-2 to the region dropdown and uses the service defaults for account, serviceShortName and logGroup
       }
     }
  }
}
```
````

# Adding configuration to a page
> 💡 **Note** If you include multiple `srConfig` configurations on the same page, they are overlayed in the order they appear on the page.

## Inline configuration
You can add inline configuration to a page by adding a `#srConfig` code block.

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