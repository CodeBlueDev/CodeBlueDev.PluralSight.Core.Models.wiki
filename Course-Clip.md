A Course Clip model will be created via deserialization of the Course Module JSON response. Multiple Course Clip models can be included in the JSON response but the properties for each Course Clip will remain the same.

### Course Clip Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course Clip. Usually a combination of the hyphen separated course id, author, module id, and course clip title.|
|Title|The title of the PluralSight Course Clip.|
|Duration|The duration of the PluralSight Course Clip.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course Clip.|

### Course Clip Sample JSON

```json
{
  "id":"windows-forms-best-practices|mark-heath|windows-forms-best-practices-m1|windows-forms-best-practices-m1-01",
  "title":"Module Introduction",
  "duration":"PT57.051S",
  "playerUrl":"/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live"
}
```