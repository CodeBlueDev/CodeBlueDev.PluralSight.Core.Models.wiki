A Course Module model will be created via deserialization of the Course JSON response. One or more Course Module models can be contained in the Course JSON but the properties for each Course Module will remain the same.

### Course Module Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course Module. Usually a combination of the hyphen separated course id, author, and module id.|
|ModuleId|The globally unique identifier of the PluralSight Course Module.|
|DeprecatedId|The deprecated id of the PluralSight Course Module.|
|AuthorId|The globally unique identifier of the PluralSight Author.|
|Title|The title of the PluralSight Course Module.|
|Duration|The duration of the PluralSight Course Module.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course Module.|
|[Clips](#course-module-clip)|The PluralSight Course Clip(s) associated with the Course Module.|

### Course Module Sample JSON

```json
{
  "id": "windows-forms-best-practices|mark-heath|windows-forms-best-practices-m1",
  "moduleId": "4617ec56-4a2b-4a4b-8e05-a82d558079e1",
  "deprecatedId": "mark-heath|windows-forms-best-practices-m1",
  "authorId": "75098b43-9787-43af-ab9d-a1994cede9a4",
  "title": "Creating Excellent Windows Forms Applications",
  "duration": "PT1620.7300000S",
  "playerUrl": "/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "clips": [
    {
      ...
    },
    ..
  ]
}
```