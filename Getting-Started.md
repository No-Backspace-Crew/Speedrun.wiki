# Installation
1. Install [Tampermonkey](https://www.tampermonkey.net/) if you don't already have it.
2. Install [Speedrun](https://github.com/No-Backspace-Crew/Warp/raw/main/Speedrun.user.js)
3. [Reload](?reload) this page

# See some examples

# Learn the basics
## Using a template
A template reduces the amount of code you need to write to do something.  Surround your content with code fences, put the #template you want to use on a new line and enter your content.  This will use the copy template to copy something to the clipboard.

```
#copy
This was copied by ${user}
```

## Prompting for inputs
To prompt the user to enter something, surround what you want to prompt the user for with 3 tildes.

```
#copy
This is ${user}'s favorite color: ~~~Favorite Color~~~
```

## Running Javascript
To use Javascript wrap content with `${}`

```
#copy
This is ${user.toUpperCase()}'s favorite color: ~~~Favorite Color~~~
```

## Getting Credentials
Hold on champ, first you need to configure credentials.

# Using it with AWS credentials

## Create Speedrun Roles
Follow [this wiki](Creating-Speedrun-Roles) to create the necessary Speedrun roles and to register your AWS account

## Install `srinit`
`srinit` is a command line tool that authenticates you with GitHub so you can assume speedrun roles you have permissions to

```
#copy
python3 -m pip install --extra-index-url https://speedrun.nobackspacecrew.com/packages srinit
```

# How it works


