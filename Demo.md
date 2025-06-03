[![speedrun required](https://img.shields.io/badge/speedrun_required-click_to_install-blue?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAFKElEQVR4Xu1aWUhUURjWybKissWahvYyzBIbairJkvYsilYqqCCSIjCMkGijXoKgjWiFDHpoeYg2WolswzKspGwVsc0WTMYS222x5T9+0fm513O7M8LUufPyzzn33DPnfN/3L3PuDQ/T/BOu+f7DHAAcBWiOgOMCoSqA9NjY7zWtbXNhYVDIC8oktQGitgBg48uioyVcW3ifUvtVfnuyq8vKyAaqhJBTgLYAmG2cu1fU9AfUVbEvJihKCBkFOABUR/3hzRoSs1nlHyTy0Z/SW/j+1x6fJSW0zsmxRaatm2oz6msLwJjkGMr7cVVewndafCnZ4qyPZC9GvCXLlQAyMs4K5eD62Nyblsi1NKg2GOdz/ncAJPcZIVVy2dfP1Aj2ogGTaTyY93RrRhi1jKsnYZWRfkdiuk8dwfz1byJmIHZYrQ9qTQHaAoCNFw/fIjH3ubSQ2l1vbyXLFcEVkDDBTeNczWcI6xtHNnXKXLItSsrJVvqFIvCxyjzGB10B2gLAN57QqTGBfPuxiN5o5+XmURtKABP9IpvQ14WTRX6H70MBEs0/G6U5u6hr40ERI9ZdPmiLTFs38cX8amsLANLX0Q3rCZfxmRFkv7y4RDbi3SGy4TOzJdyghJ4lOdT/wX+TLJSAbOBNzTDCO2zJwr0BMY9JA1aAtgDwjVe9Foz4C4QPzz18n+yJ7AcEcsroxZTn605YQP2IDXH5wpcLvLPJIlvMKNxNbV4XWPV5rK+VezDNs+vATkOybSvAAaC6dj+yXNTuZszD12AB3NdGk6jrlieJbD13LFmePaAIn8tF13lsgcL4/JkTu1OXO0koa87ak4ZKCFgB2gLAEUebM8IVgLYn9RjFBM682fghiR66dD63RCjhyCayp0+tIRKhLM486gUek/A7thWgPQBpyYuIwaEvLkiknWsjou627HWG4PJsYMb47wrSXySG9O1FhiuhInMW9Ud506VxO97Po7YZ8wErQDsADnfxSf/v+7eONCOP+q+8rCQ78WGeVAcg3yPa80l4fYAKsShhPg31JfrkW67dkJgPq25X5G+mftU5hOUYoC0A2DhnHAzfq4wjpHtEFpA1G5c2aKUxg0wCPLrjMj9gwXnDbyX9JfOWY4D2ALxMSpJ8f2dxZwJvxfM9hu6zqu1MGj+ovjjN7eoWeXtW1ACyqPy4L8P3i1fH1jgvmMvyiFNj/lH5PB+vjAHaAsClz6O6Ifx/dJopAfMgJqASxL9CVHaXYsQpMRRUP3qg9JPn756V2sg2qnVZVoD2AHDp/60CgLRKCZyRIfHDqOtTmThR4h+8J4B+PCOMuCfOBvH+gNVnhaYxQHsA4AJjU0S0PX5anNPb9TWuhMSRVyVywRyyDOoKs9/j66uaKk6Vq+6Kp8d4f0ClBFMFaA8A6Pm43U3R2K6PYR4OKBjnFaVZfWEYEH52Yt5RGc9oiCtevFtUvrQpWdsKcACoRuBLWjtSAHzMtf+Noe/yLMHTKH/Lq6hUnPAgz9vNMlxhUAIUW3fbsxqLPWUlqD0AQJgDgWiL60Acbfg4mPZ/f0KXENWRFfi/SLtK4DEG6whYAQ4ALPyiQML7ejw7gEHcpqobgqUEzDOnwyNpxQFnAZ5+tAeAAxKstl0l2GUe61ZmgWBtUDWP9gAAIDMgkE0ufmogYQmfx3kBzglUsSfkFOAAwHyEK6FleEepcsRwszpD5XIhqwAzJWgHAGfQ7qM4lRJCJguoFqo9ACqA7F7/ZxRgd4Oq+xwAVAj979d/ALo5bH2kwaUtAAAAAElFTkSuQmCC&style=flat)](https://github.com/No-Backspace-Crew/Speedrun/wiki/Getting-Started#installation)

> [!IMPORTANT]
> The blocks on this page require you to approve permissions for the Speedrun Prod GitHub App.  These permissions enable Speedrun to authorize access to AWS roles based on your GitHub username, teams and organizations.

# Querying CloudWatch Logs

As a side hustle, you landed a rover on the moon to collect moon rocks.  The rover emits telemetry logs and metrics to CloudWatch and you want to see why it keeps throwing faults at the 55th minute of every hour. You are also interested in how many rocks you are missing out on.  

1. Click the ${\textsf{\color{lightgreen}Green}}$ **Open AWS Console** button to go to the AWS Console all set up.
1. Click **Run query** in the console to execute it.  

If you'd like, change the region in the Speedrun toolbar at the top of this page to do the same thing in another account and region.

```
#CWLInsights
filter fault>0
| stats count(*), sum(rocks) by details, bin(1m)
```

> [!TIP]
> Click the **Code** tab on any block to see the underlying raw Markdown.  Click the ![copy](https://user-images.githubusercontent.com/97474956/201821050-e1acc9f6-d41f-4485-9616-0b694f211d4e.svg) icon to copy the underlying Markdown to the clipboard.

Now you want to see the timestamps when you collected more than a certain number of rocks.  Notice how it dynamically builds the query based on your input.

1. Click **Open AWS Console** then **Ok** after you've selected your number of rocks.
1. Finally click **Run query** in the console to execute it.

```
#CWLInsights
filter fault<1 and rocks > ~~~Rocks Collected {type:'select',options:['10','20','50']}~~~ |
display @timestamp, rocks |
sort by rocks desc
```

# Poking around in S3

Nina from accounts payable had an extra moment and wants to see the new sticker designs before the Bobs see them. You oblige with this link to go to the sticker bucket for the region.  I'll leave off the exact buttons you need to click, see if you understand the interface enough to do it.

```
#S3Bucket
```

But Nina has to transfer a call before you show her, so you improve the tool to go straight to the file.

```
#S3Object
~~~key=Sticker {type:'select', options: {'No Backspace Crew':'nobackspacecrew.svg','Speedrun':'speedrun.svg'}}~~~
```

# Invoking a Lambda

Now you want someone to say "Hello" to you, but you're working from home, so you get a Lambda to greet you instead.  It copies the result to the clipboard in addition to showing you the result inline if you want to paste it somewhere.

```
#!lambda {functionName:"HelloWorldService"}
{
  "name": "~~~Name {default:'Samuel L. Jackson'}~~~"
}
```

Ok, you are feeling greeted, but you're hungry.  You go to your rec room to use the Lambda powered warm nuts dispenser.  Somehow it knows your GitHub login!  It copies the result to the clipboard in addition to showing you the result inline if you want to paste it somewhere.

```
#!lambda {functionUrl:"${lambdaFunctionUrl}"}
{
  "warmed": ~~~Warm the nuts? {type: 'checkbox', default:true}~~~
}
```

# Invoking a Step Function

Now it's dinner time.  You heard from your coworker George that there is a place called "Hot Soup" down the street that serves delicious soups but the owner Yev can be a bit feisty.  They've moved to using an online ordering system powered by Step Functions.  You decide to order a soup.  Click the **Run** button below to put in your soup order.  See if Yev decides to give you a soup.

```
#!stepfunction {functionName:'HotSoup', inputTitle:'Order a soup', required:true}
{
   "message" : ~~~Soup order {type:'textarea', transform:'JSON.stringify(value)',default:'Hi Yev, your hair looks nice, can I have a Minestrone?',label:"Enter your soup order. Ask nicely and don't push it."}~~~
}
```

# Querying a DynamoDB table

Your boss wants to know how many occurrences of a word are in the Nickelback song [Photograph](https://www.youtube.com/watch?v=BB0DU4DoPP4). Luckily you have a database with the word frequency mirrored across two AWS accounts in separate regions for availability.  You throw this together to get him off your (Nickel)back. He 😍's it and you get a raise.

```
#DDBItem {tableName:'nickleback-lyrics'}
~~~partitionKey=Lyric {transform:'value.toLowerCase().trim()', default:'photograph'}~~~
```

> [!NOTE]
> To run this next command; first [[install and run srinit|Getting-AWS-Credentials#getting-cli-credentials)]] to authenticate your command line and [install the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (if you don't already have it). Feel free to skip to [Deep link to a site](#deep-link-to-a-site) if you'd rather do these steps later.

And because your Mom's [Dec PDP-1](https://en.wikipedia.org/wiki/PDP-1#/media/File:DEC_PDP-1_Demo_Lab_at_Mountain_View's_Computer_History_Museum.jpg) doesn't have a browser, and she already has everything in the JC Penny catalog, you make her a Nickelback lyric command line tool for Christmas:

```
#copy.withCreds {forceNewCreds:true}
aws dynamodb get-item --table-name nickleback-lyrics \
--key $'{"word":{"S":"~~~partitionKey=Lyric {transform:'bashEscape(value.toLowerCase().trim())', default:'photograph'}~~~"}}' \
--query Item.occurences \
--output text
```

# Deep link to a site

You want to tell everyone about when you demoed to the CEO of GitHub, but 10% of the time rick-roll them.

```
#link
https://youtu.be/${Math.random() < (1.0/10)?'dQw4w9WgXcQ':'fu_MC0rujXw'}
```

But then you're like, why don't I just embed the video instead:

```
#!YouTube
fu_MC0rujXw
```

# Copy the current epoch time to the clipboard

Generation X has this weird fascination with how many milliseconds have elapsed since 1970.  You can never remember the command to calculate it, so you make this to keep them fascinated.

```
#copy
//Epoch time is
${Date.now()}
```

# Complaint Letter
You want to file a complaint about the documentation quality. **Note** You must be signed into GitHub for it to populate your username in the signature.

```
#download {'filename':'complaint.txt', 'words':['difficult','unclear','obtuse','unpolished','hard']}
${dayjs().format('MM-DD-YYYY')}

Dear ~~~Name {default:'Adam'}~~~,

Your docs did me dirty.  There were so many steps! They were so ${randWord(words)}!
I've submitted a pull request to improve them and make them easier.

Cheers,
${user}
```

# What is this sorcery?

The [Getting Started](Getting-Started#learn-the-basics) page goes into more details about the markdown syntax and how it all works.

Below if you look for `#srConfig` you'll see how little config is powering all of this.  The trust policy on the Demo role is set to allow any GitHub user that is using the Speedrun app.

```json5
#srConfig
{
    role: 'Demo',
    services: {
       DecacornService: {
          bucket:"speedrun-demo-stickers-${region}",
          logGroups:"/aws/lambda/MoonRocksService",
          regions: {
            "us-west-2" : {
              account: '205348963185',
              lambdaFunctionUrl: 'a2bocmnz4calxsxunj4ht7uibm0qcbsm'
            },
            "us-east-2" : {
              account: '330023003565',
              lambdaFunctionUrl: 'g37mubrn2y3mlbqacsow64wz4m0rfjky'
            }
          } 
       } 
    },
    "function:randWord": {
      "args" : ["words"],
      "body" : "return words[Math.floor(Math.random()*words.length)]"
    },
    srShowConfig: true
}
```

<details><summary>Super Secret Squirrel Clearance Required</summary>
<p>

# Administrator access
Sorry, you won't have access to this elevated privilege role, it is for `perpil` only.  But you can click these red buttons anyway and get denied.

## AWS Console
```
#federateService {role:'Administrator'}
```

## CLI
```
#copy.withCreds {role:'Administrator'}
```

</p>
</details>
