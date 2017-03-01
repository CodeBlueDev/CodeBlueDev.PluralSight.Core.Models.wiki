The top level object. A Course model will be created via deserialization. Only a single Course model should be contained in the JSON response.

### Course Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course. Typically is the hyphen separated version of the course name.|
|PublishedOn|The date the PluralSight Course was published on. The date PluralSight released the course.|
|UpdatedOn|The date the PluralSight Course was last updated on.|
|Title|The title of the PluralSight Course.|
|ShortDescription|The short description of the PluralSight Course.|
|Description|The description of the PluralSight Course.|
|[Level](#course-level)|The PluralSight Course level.|
|Duration|The duration of the PluralSight Course.|
|PopularityScore|The popularity score of the PluralSight Course.|
|HasTranscript|A value indicating whether the PluralSight Course has a transcript.|
|HasAssessment|A value indicating whether the PluralSight Course has an assessment.|
|HasLearningCheck|A value indicating whether the PluralSight Course has a learning check.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course.|
|[SkillPaths](#skill-path)|The skill paths the PluralSight Course is a part of.|
|[Retired](#retired)|The retired status of the PluralSight Course including a reason and replacement course.|
|[Rating](#course-rating)|The rating of the PluralSight Course.|
|[Modules](#course-module)|The Course Modules associated with the PluralSight Course.|
|[CourseImage](#course-image)|The PluralSight Course image(s).|
|[Authors](#author)|The PluralSight Course Author(s).|
|Audiences|The intended audience(s) for the PluralSight Course.|

### Course Sample JSON
```json
{
  "id":"windows-forms-best-practices",
  "publishedOn":"2014-09-27T00:00:00Z",
  "updatedOn":"2014-09-27T00:00:00Z",
  "title":"Windows Forms Best Practices",
  "shortDescription":"This course demonstrates several best practices for Windows Forms application development by gradually improving a demo application. Topics covered include resizing, layout, accessibility, maintainable code, localization, usability, testability, threading, exception handling, custom control creation, and interoperability.",
  "description":"This course demonstrates several best practices for Windows Forms development by taking a demo application and gradually improving it to improve the user experience and code quality. We'll see how you can improve the layout and resizing of your application, and how you can make it more accessible, usable, and navigable from the keyboard. We'll explore how to approach localization, exception handling, and threading. We'll also devote time to various patterns that will help you write more maintainable and testable code. Finally, we'll provide guidelines for creating your own custom controls, and see how you can interoperate other technologies such as hosting web and WPF content within a Windows Forms application.",
  "level":"Intermediate",
  "duration":"PT4H35M57S",
  "popularityScore":257732,
  "hasTranscript":true,
  "hasAssessment":true,
  "hasLearningCheck":true,
  "playerUrl":"/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "audiences":[
    "software-development"
  ]
}
```