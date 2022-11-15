# Querying a DynamoDB table

Your boss wants to know how many occurrences of a word are in the Nickleback song [Photograph](https://www.youtube.com/watch?v=BB0DU4DoPP4). Luckily you have a database containing the answer mirrored across two AWS accounts and in two geographically separate regions for availability.  You whip this together, slack him the link, he 😍's it and you get a raise.

```
#DDBItem {tableName:'nickleback-lyrics'}
~~~key=Lyric {transform:'value.toLowerCase().trim()'}~~~
```

And because your Mom's [Dec PDP-1](https://en.wikipedia.org/wiki/PDP-1#/media/File:DEC_PDP-1_Demo_Lab_at_Mountain_View's_Computer_History_Museum.jpg) doesn't have a browser, and she already has everything in the JC Penny catalog, you make her a command line tool for Christmas:

```
#copy.withCreds
aws dynamodb get-item --table-name nickleback-lyrics \
--key $'{"word":{"S":"~~~key=Lyric {transform:'bashEscape(value.toLowerCase().trim())'}~~~"}}' \
--query Item.occurences \
--output text
```

```
#S3Bucket
```

```
#S3Object
~~~key=Sticker {type:'dropdown', options: {'No Backspace Crew':'nobackspacecrew.svg','Speedrun':'speedrun.svg'}}~~~
```
```
#federateService {role:'Administrator'}
```

```
#srConfig
{
    role: 'Demo',
    services: {
       DecacornService: {
          bucket:"speedrun-demo-stickers-${region}",
          regions: {
            "us-west-2" : {
              account: '205348963185',
            },
            "us-east-2" : {
              account: '330023003565'
            }
          } 
       } 
    },
    srServiceFilter:'DecacornService'
}
```