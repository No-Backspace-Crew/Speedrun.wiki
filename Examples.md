# Query DynamoDB table

Your boss wants to know how many occurrences of a word are in the Nickleback song [Photograph](https://www.youtube.com/watch?v=BB0DU4DoPP4). Luckily you have a database containing the answer in two accounts in two geographically separate regions.  You whip this together, slack him the link and he 😍's it and you get a raise.

```
#DDBItem {tableName:'nickleback-lyrics'}
~~~key=Lyric {transform:'value.toLowerCase().trim()'}~~~
```

```
#srConfig
{
    role: 'Demo',
    services: {
       ThunderFlow: {
          regions: {
            "us-west-2" : {
              account: '205348963185'
            }
          } 
       },
       MoonYeet: {
         regions: {
           "us-east-2" : {
             account: '330023003565'
           }
         }
       } 
    },
    srServiceFilter:['ThunderFlow','MoonYeet']
}
```