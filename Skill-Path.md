A Skill Path model will be created via deserialization of the Course JSON response. Multiple Skill Path models can be included in the JSON response but the properties for each Skill Path will remain the same.

### Skill Path Properties
|Property |Description|
|:-------:|-----------|
|Id|The Guid id of the PluralSight Skill Path.|
|IconUrl|The icon url of the PluralSight Skill Path.|
|Retired|A value indicating whether the PluralSight Skill Path is retired.|
|Title|The title of the PluralSight Skill Path.|
|Url|The url of the PluralSight Skill Path.|
|UrlSlug|The url slug of the PluralSight Skill Path.|


### Skill Path Sample JSON

```json
{
  "id":"aa6392b6-3da4-4698-8b48-b71f11af3213",
  "iconUrl":"https://pluralsight.imgix.net/paths/path-icons/csharp-e7b8fcd4ce.png",
  "retired":false,
  "title":"C#",
  "url":"/paths/skills/csharp",
  "urlSlug":"csharp"
}
```