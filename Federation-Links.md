# Overview
It is possible to use the Speedrun API directly to federate into the AWS console.  With federation links, you don't need to have the Speedrun script installed.  These links are bookmarkable and shareable, and, as long as the callee is authorized to access to the role, the link works.  To call the API directly, you need the AWS `account` id, Speedrun `role` name and optional `destination`.

# Automatically building the link

Use the Speedrun button in the toolbar of the AWS console to automatically build and copy a federation link for the current console url in the current role to the clipboard.  

<img width="538" alt="image" src="https://user-images.githubusercontent.com/97474956/220422715-5ac37c8d-fe43-409e-8e76-a76b17873897.png">

> [!TIP]
> If you have federated into the console using Identity Center or Account Access Manager, Speedrun will build a link that uses [Identity Center Shortcut Links](https://docs.aws.amazon.com/singlesignon/latest/userguide/createshortcutlink.html) or [AAM Shortcut Links](https://docs.aws.amazon.com/IAM/latest/UserGuide/aam-user-access-to-aws-accounts.html#aam-shortcut-links) instead of the Speedrun Credentials Broker.

# Manually building a link

Use the federate endpoint and set the `account`, `role`, and URI encoded console `destination`. If you are using the multisession console, add a `logoff=false`. It requires cookies to be enabled to work.  This helper will help you build the link and URI encode the console destination.

```
#copy
https://speedrun-api.us-west-2.nobackspacecrew.com/v1/federate/~~~Account~~~?role=~~~Role~~~&logoff=~~~MultiSession Aware? {type: 'checkbox', transform:'!value'}~~~&destination=~~~Console Destination {transform:'encodeURIComponent(value)'}~~~
```

# Setting the session duration
If you'd like to change the session duration to something other than 1 hour, you can set the `duration` parameter.  This [doc](https://github.com/No-Backspace-Crew/Speedrun/wiki/Variables#roleduration) describes how it determines the units of the value.  For example if you set it to 3, it's in hours, if you set it to 15 it's in minutes.