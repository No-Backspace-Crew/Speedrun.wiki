# Usage
Javascript can be used to transform inputs, generate strings, manipulate content and access variables.  Anything between `${}` is interpolated as a [Template string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) Everything between `${}` must be on 1 line.

# Variables
Interpolate a variable with `${variableName}`

```
#copy
${user}
```

# Built-in Variables
|Name|Description|Example
|---|---|---
|user|username of GitHub user|perpil
|region|region|us-east-2
|account|account|123456789120
|partition|aws partition for region|aws

# Functions
Aside from the standard Javascript functions like `String.toLowerCase()` there are several built-in functions and a few libraries available.

|Function|Description|Parameters|Example
|---|---|---|---
|arrayify|Converts a string or array into an array|str \|\| [str]|`arrayify("str") = ["str"]`<br>`arrayify(["str","str2"])` = `["str","str2"]`
|bashEscapeForSingleQuotes|Escapes single quotes for Bash shells|str|`bashEscapeForSingleQuotes("a'b")` = `"a'\''b"`
|dayjs|The [day.js](https://day.js.org/) library|See docs|`dayjs().format()` = `"2022-08-17T15:02:17-07:00"`
|encodeCloudWatchInsightsParam|Encodes a string for usages as a parameter in a Cloudwatch Insights url|str|`encodeCloudWatchInsightsParam("/lambda/speedrun-federation")` = `"\*2flambda\*2fspeedrun-api"`
|encodeCloudWatchURL|||
|firstGroup|||
|firstNonNull|||
|includesSearch|||
|lastLine|||
|nullSafe|||
|prefixSearch|||
|prepend|||
|prettyJSON|||
|regexSearch|||
|srTimestamp|||
|stringify|||
|XRegExp|||
|_||||


# Writing your own functions