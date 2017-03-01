An Author model will usually be created via deserialization of the Course JSON response. Multiple Author models can be included in the JSON response but the properties for each Author will remain the same.

### Author Properties
|Property |Description|
|:-------:|-----------|
|Id   |The web friendly value that represents the PluralSight Author's name. Usually consists of the Author's first and last name separated by a '-'. The value is often used in PluralSight web requests (such as viewing all videos by an Author).|
|FirstName|The Author's first name.|
|LastName |The Author's last name. |
|DisplayName| The Author's display name.|

### Author Sample JSON
```json
{
    "id":"mark-heath",
    "firstName":"Mark",
    "lastName":"Heath",
    "displayName":"Mark Heath"
}
```