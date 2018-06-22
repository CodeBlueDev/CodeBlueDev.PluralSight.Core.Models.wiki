A Course Clip model will be created via deserialization of the Course Module JSON response. Multiple Course Clip models can be included in the JSON response but the properties for each Course Clip will remain the same.

### Course Module Clip Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course Clip. Usually a combination of the hyphen separated course id, author, module id, and course clip title.|
|ClipId|The globally unique identifier for the PluralSight Module Clip.|
|DeprecatedId|The deprecated identifier for the PluralSight Module Clip.|
|Title|The title of the PluralSight Course Clip.|
|Duration|The duration of the PluralSight Course Clip.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course Clip.|
|Ordering|The zero-based index order of the PluralSight Module Clip in the PluralSight Course Module.|

### Course Module Clip Sample JSON

```json
{
  "id": "windows-forms-best-practices|mark-heath|windows-forms-best-practices-m1|windows-forms-best-practices-m1-01",
  "clipId": "d9b3e34e-7ddd-4201-a703-0145fbb689f7",
  "deprecatedId": "mark-heath|windows-forms-best-practices-m1|windows-forms-best-practices-m1-01",
  "title": "Module Introduction",
  "duration": "PT57.0510000S",
  "moduleTitle": "Creating Excellent Windows Forms Applications",
  "playerUrl": "/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "ordering": 0
}
```