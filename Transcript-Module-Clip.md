A Transcript Module Clip model will be created via deserialization of the Transcript Module JSON response. Multiple Transcript Clip models can be included in the JSON response but the properties for each Transcript Clip will remain the same.

### Transcript Module Clip Properties
|Property |Description|
|:-------:|-----------|
|Title|The title of the [Course Module](#course-module) the Transcript is for.|
|PlayerUrl|The url of the [Course Module](#course-module) the Transcript is for.|
|[Segments](#transcript-module-clip-segment)|The Transcript Segment(s) associated with the Transcript Clip.|

### Transcript Module Clip Sample JSON

```json
{
  "title": "Module Introduction",
  "playerUrl": "//app.pluralsight.com/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "segments":[
  ]
}
```