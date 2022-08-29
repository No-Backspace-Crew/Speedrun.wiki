# Prequisites
Getting AWS credentials requires you to either have configured your personal AWS account in settings and created the necessary Speedrun roles, or to have setup some [Speedrun Configuration](Speedrun-Configuration) for the page.

# 
# Getting CLI credentials
> **Note** Getting CLI credentials requires that you have a working version of perl installed on your computer and a bash or zsh like shell.  If you don't have this setup, you can use [AWS CloudShell](https://aws.amazon.com/cloudshell/)

# Launching CloudShell
If you have configured your personal AWS account role in settings to have at least [these permissions](https://docs.aws.amazon.com/cloudshell/latest/userguide/sec-auth-with-identities.html) launch it using the button below.

```
#federate {"path":"cloudshell"}
```