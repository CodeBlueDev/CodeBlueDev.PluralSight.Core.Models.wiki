A Transcript Module Clip Segment model will be created via deserialization of the Transcript Module Clip JSON response. Multiple Transcript Module models can be included in the JSON response but the properties for each Transcript Module will remain the same.

### Transcript Module Clip Segment Properties
|Property |Description|
|:-------:|-----------|
|Text|The transcript text at a given point in time.|
|DisplayTime|The display time where the transcript text occurs.|

### Transcript Module Clip Segment Sample JSON

```json
{
  "text": "Hi, my name's Mark Heath",
  "displayTime": 2.0
}
```