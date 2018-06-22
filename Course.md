The top-level object for PluralSight course content. A Course model will be created via deserialization of the PluralSight Course JSON. A single Course model should be contained in the JSON response.

### Course Properties
|Property |Description|
|:-------:|-----------|
|Id|The id of the PluralSight Course. Typically is the hyphen separated version of the course name.|
|CourseId|The globally unique identifier for the PluralSight Course.|
|PublishDate|The date the PluralSight Course was published on. The date PluralSight released the course.|
|UpdateDate|The date the PluralSight Course was last updated on.|
|DisplayDate|The date to display with the PluralSight Course.|
|Title|The title of the PluralSight Course.|
|ShortDescription|The short description of the PluralSight Course.|
|Description|The description of the PluralSight Course.|
|[Level](#course-level)|The PluralSight Course level.|
|Duration|The duration of the PluralSight Course.|
|PopularityScore|The popularity score of the PluralSight Course.|
|CourseImageUrl|The URL for the image used with the PluralSight Course.|
|PlayerUrl|The PluralSight player url used to launch the web player for the PluralSight Course.|
|IsLearningCheckAvailable|A value indicating whether the PluralSight Course has a learning check.|
|IsTranscriptAvailable|A value indicating whether the PluralSight Course has a transcript.|
|[Rating](#course-rating)|The rating of the PluralSight Course.|
|[CourseImage](#image)|The PluralSight Course image.|
|[Image](#image)|A PluralSight Course image.|
|Audiences|A collection of one or more intended audiences the PluralSight Course may appeal to.|
|[Modules](#course-module)|The Course Modules associated with the PluralSight Course.|
|[Authors](#author)|The PluralSight Course Author(s) associated with the PluralSight Course.|
|[SkillPaths](#skill-path)|The skill paths the PluralSight Course is a part of.|

### Course Sample JSON
```json
{
  "id": "windows-forms-best-practices",
  "courseId": "24f3e2ce-88bc-44f5-a9b7-3b0f326c3494",
  "slug": "windows-forms-best-practices",
  "publishedOn": "2014-09-27",
  "updatedOn": "2014-09-27",
  "displayDate": "2014-09-27",
  "title": "Windows Forms Best Practices",
  "shortDescription": "This course demonstrates several best practices for Windows Forms application development by gradually improving a demo application. Topics covered include resizing, layout, accessibility, maintainable code, localization, usability, testability, threading, exception handling, custom control creation, and interoperability.",
  "description": "This course demonstrates several best practices for Windows Forms development by taking a demo application and gradually improving it to improve the user experience and code quality. We'll see how you can improve the layout and resizing of your application, and how you can make it more accessible, usable, and navigable from the keyboard. We'll explore how to approach localization, exception handling, and threading. We'll also devote time to various patterns that will help you write more maintainable and testable code. Finally, we'll provide guidelines for creating your own custom controls, and see how you can interoperate other technologies such as hosting web and WPF content within a Windows Forms application.",
  "level": "Intermediate",
  "duration": "PT16562.2140000S",
  "rating": {
    ..
  },
  "popularityScore": 229685,
  "courseImageUrl": "https://pluralsight.imgix.net/course-images/windows-forms-best-practices-v1.jpg",
  "courseImage": {
    ..
  },
  "image": {
    ..
  },
  "audiences": [
    "software-development"
  ],
  "modules": [
    {
      ..
      "clips": [
        {
          ..
        },
        ..
      ]
    },
    ..
  ],
  "playerUrl": "/player?course=windows-forms-best-practices&author=mark-heath&name=windows-forms-best-practices-m1&clip=0&mode=live",
  "authors": [
    {
      ..
    }
  ],
  "skillPaths": [
    {
      ..
    }
  ],
  "hasLearningCheck": true,
  "hasTranscript": true
}
```