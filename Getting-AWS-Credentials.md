# Prequisites
Getting AWS credentials requires you to either have configured your personal AWS account in settings or to have setup some [Speedrun Configuration](Speedrun-Configuration) for the page. Follow the instructions on [this page](https://github.com/No-Backspace-Crew/Speedrun/wiki/Getting-Started#configuring-speedrun-for-obtaining-aws-credentials) to setup one of the supported credentials brokers (Speedrun, Identity Center, Account Access Manager or Granted).

## Federating into the AWS Console
To federate into the AWS console, use the `#federate` or `#federateService` template.  To use federate, you must set the value of `path` or the wiki content to the path in the AWS console.  For example to federate into S3, you could either do this:

```
#federate {"path":"s3"}
```

Or this:
```
#federate
/s3/home?region=${region}
```

# Getting CLI credentials
> [!NOTE]
> If you are using the Speedrun credentials broker, getting CLI credentials requires that you have a working version of `perl` installed on your computer and a `bash` or `zsh` like shell.  If you don't have this setup, you can use [AWS CloudShell](https://aws.amazon.com/cloudshell/).  On Windows, you need something akin to [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) installed.

1. First [[install srinit|Getting-Started#install-srinit]]
2. Each day run `srinit` once to authenticate your account.

## Requesting CLI credentials with a template
To wrap a command with credentials, either set `"credentials": true` (in your template or config) or add the `.withCreds` extension when you use the template i.e. use `#copy.withCreds`

```
#copy.withCreds
aws sts get-caller-identity
```

# Launching CloudShell
If you have configured your personal AWS account role in settings to have at least [these permissions](https://docs.aws.amazon.com/cloudshell/latest/userguide/sec-auth-with-identities.html) launch it using the button below.  

> [!NOTE]
> The $HOME directory is unique per Account/Role/Username. To only require installing `srinit` into the $HOME directory once per user, it is recommended that each user uses a personal AWS account and role to access CloudShell.  Otherwise each user will need to install `srinit` in every account and role they want to use CloudShell.  Users can access any account/role they have access to regardless of what account they run CloudShell in.
```
#federate {"path":"cloudshell"}
```