An Author model will usually be created via deserialization of the Course JSON response. One or more Author models can be included in the Course JSON response but the properties for each Author model will remain the same.

### Author Properties
|Property |Description|
|:-------:|-----------|
|AuthorId|The globally unique identifier for the PluralSight Author.|
|Id|The web friendly value that represents the PluralSight Author's name. Usually consists of the Author's first and last name separated by a '-'. The value is often used in PluralSight web requests (such as viewing all videos by an Author).|
|Handle|The Author's handle.|
|FirstName|The Author's first name.|
|LastName |The Author's last name. |
|DisplayName| The Author's display name.|

### Author Sample JSON
```json
"authors": {
  "authorId": "75098b43-9787-43af-ab9d-a1994cede9a4",
  "id": "mark-heath",
  "handle": "mark-heath",
  "firstName": "Mark",
  "lastName": "Heath",
  "displayName": "Mark Heath"
}
```