# What is it?
Wikis can tell you how to do something, but can't do it for you.  Speedrun adds run buttons and context to your wiki so your team can do it with a click.

# Why?
Following steps in a wiki requires you to think and takes time.  It might require you to select text, find and replace, copy and paste, gather and format inputs and get credentials.  Thinking opens the door for mistakes.  The obvious solution is to create a website that minimizes the thinking and only prompts you for what it doesn't know.  However, creating a website and maintaining it is bullshit that you don't have time for.  Speedrun flips the table on this approach.  With minimal markdown in your wiki entries, Speedrun knows what you are trying to do, augments it with context from what you've been doing and only asks smart questions so you can click a button, do it, and get back to living your life.

# Use Cases
1. Creating executable runbooks
1. Dynamically deeplinking into the AWS console or any website
1. Wrapping a command line with a UI
1. Reducing toil, clicks, and user error
1. Enable a non-technical user to click a button to do something
1. Encouraging least privilege access by reducing effort to use scoped-down roles
1. Encouraging a "Fix It" culture, it's easier to do it than put it in the backlog
1. Auditing who did what, every AWS interaction is associated with a user and can be seen in CloudTrail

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
Templates live in the `templates` section of the config.  They have a `name`, `type` (one of copy, federate, or link) and `value` (the template content).  Variables defined in the template other than `type` and `value` are available when the template is used.

```
#copy.raw {"stripComments":true}
#srConfig
{
   "templates" : {
       "name" : {
           "type" : "copy|federate|link",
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