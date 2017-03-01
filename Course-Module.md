A Course Module model will be created via deserialization of the Course JSON response. Multiple Course Module models can be included in the JSON response but the properties for each Course Module will remain the same.

### Course Module Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course Module. Usually a combination of the hyphen separated course id, author, and module id.|
|Title|The title of the PluralSight Course Module.|
|Duration|The duration of the PluralSight Course Module.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course Module.|
|[Clips](#course-clip)|The PluralSight Course Clip(s) associated with the Course Module.|

### Course Module Sample JSON

```json
{
  "id":"windows-forms-best-practices|mark-heath|windows-forms-best-practices-m1",
  "title":"Creating Excellent Windows Forms Applications",
  "duration":"PT27M",
  "playerUrl":"/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
}
```