# Query DynamoDB table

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