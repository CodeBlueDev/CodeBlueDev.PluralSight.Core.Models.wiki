A Course Rating model will be created via deserialization of the Course JSON response. Only a single Course Rating model should be contained in the JSON response.

### Course Rating Properties
|Property |Description|
|:-------:|-----------|
|Average|The average rating for the course.|
|RatersCount|The number of users that have rated the course.|

### Course Rating Sample JSON

```json
{
  "average":4.6,
  "ratersCount":298
}
```