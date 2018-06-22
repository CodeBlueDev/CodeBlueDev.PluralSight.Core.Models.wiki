A Transcript Module model will be created via deserialization of the Transcript JSON response. Multiple Transcript Module models can be included in the JSON response but the properties for each Transcript Module will remain the same.

### Transcript Module Properties
|Property |Description|
|:-------:|-----------|
|Title|The title of the [Course Module](#course-module) the Transcript is for.|
|PlayerUrl|The url of the [Course Module](#course-module) the Transcript is for.|
|[Clips](#transcript-module-clip)|The Transcript Clip(s) associated with the Transcript Module.|

### Transcript Module Sample JSON

```json
{
  "title": "Creating Excellent Windows Forms Applications",
  "playerUrl": "//app.pluralsight.com/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "clips": [
  ]
}
```