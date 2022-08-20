## Templates

A template is a reusable blueprint that defines what you are trying to do.  When you reference one, your wiki entry must only provide the content needed by the template; it relies on the template for the rest.  Use templates when you repeatedly are doing the same thing, i.e. if you constantly need to go to an item in a dynamo table, define a template that takes a table name and an item key like this called `DDBItem`: 

```
#copy.raw
"DDBItem": {
            "type" : "federate",
            "value" : "dynamodbv2/home?region=${region}#edit-item?table=${tableName}&itemMode=2&pk=${key}&sk${typeof searchKey === 'undefined' ? '' : `=${searchKey}`}&route=ROUTE_ITEM_EXPLORER"
}
```

so that all you need to put on your wiki to is the template name, a table name and a prompt for the key like this:

```
#copy.raw.noPrompts
#DDBItem {"tableName":"state"}
//Prompt user to enter the key
~~~key=State Identifier~~~
```

### Syntax
Templates live in the `templates` section of the config.  They have a `name`, `type` (one of copy, federate, download, or link) and `value` (the template content).  Variables defined in the template other than `type` and `value` are available when the template is used.

```
#copy.raw {"stripComments":true}
#srConfig
{
   "templates" : {
       "name" : {
           "type" : "copy|federate|link|download",
           "value" : "template content use ${content} to reference wiki content"
       }
   },
   "services" : {
       "ServiceName" : {
           "config" : {
               "us-east-1" : {
                   //config for us-east-1 region goes here
               }
               "aws" : {
                   //config for aws partition goes here
               }
           }
       }
   }
}
```

## Misc
### Default values
Use this syntax:
`${typeof start === 'undefined' ? '-3600' : start}`
### ignoreErrors and raw
Sometimes you don't want to interpolate anything in the wiki body.  In that case set the variable `"raw" : true` and it won't replace anything within the interpolation braces: `${}`.  If you want it to attempt to interpolate stuff between the interpolation braces but not fail if it encounters an error and leave the content as is, set the variable `"ignoreErrors" : true`