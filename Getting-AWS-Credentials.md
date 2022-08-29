# Prequisites
Getting AWS credentials requires you to either have configured your personal AWS account in settings and created the necessary Speedrun roles, or to have setup some [Speedrun Configuration](Speedrun-Configuration) for the page.

# Getting CLI credentials
> **Note** Getting CLI credentials requires that you have a working version of `perl` installed on your computer and a `bash` or `zsh` like shell.  If you don't have this setup, you can use [AWS CloudShell](https://aws.amazon.com/cloudshell/)

1. First install [[srinit|Getting-Started#install-srinit]])
2. Each day run `srinit` once to authenticate your account.

## Requesting CLI credentials with a template
To wrap a command with credentials, either set `"credentials": true` in your template or add the `.withCreds` extension when you use the template i.e. use `#copy.withCreds`

```
#copy.withCreds
aws sts get-caller-identity
```

# Launching CloudShell
If you have configured your personal AWS account role in settings to have at least [these permissions](https://docs.aws.amazon.com/cloudshell/latest/userguide/sec-auth-with-identities.html) launch it using the button below.  It is important to use a non-shared account to access cloudshell, otherwise your instance of `srinit` may be authenticated as the last person who used it.

```
#federate {"path":"cloudshell"}
```