A Retired model will be created via deserialization of the Course JSON response. Only a single Retired model should be contained in the JSON response.

### Retired Properties
|Property |Description|
|:-------:|-----------|
|IsRetired|A value indicating whether a PluralSight Course is retired.|
|Reason|The reason a PluralSight Course is retired.|
|ReplacementId|The replacement PluralSight Course Id that replaces the current PluralSight Course.|

### Retired Sample JSON

```json
{
  "isRetired":false,
  "reason":null,
  "replacementId":null
}
```