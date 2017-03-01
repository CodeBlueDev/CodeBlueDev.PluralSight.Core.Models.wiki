A Course Image model will be created via deserialization of the Course JSON response. Only a single Course Image model should be contained in the JSON response.

### Course Image Properties
|Property |Description|
|:-------:|-----------|
|CourseListUrl|The course list image url.|
|DefaultUrl|The default image url.|
|SmallUrl|The small image url.|

### Course Image Sample JSON

```json
{ 
  "courseListUrl":"//pluralsight-res.cloudinary.com/image/upload/w_120/pluralsight-static/course-images/play-by-play-csharp-q-and-a-with-scott-allen-and-jon-skeet-v1.jpg",
  "defaultUrl":"//pluralsight-res.cloudinary.com/image/upload/w_1200/pluralsight-static/course-images/play-by-play-csharp-q-and-a-with-scott-allen-and-jon-skeet-v1.jpg",
  "smallUrl":"//pluralsight-res.cloudinary.com/image/upload/w_400/pluralsight-static/course-images/play-by-play-csharp-q-and-a-with-scott-allen-and-jon-skeet-v1.jpg"
}
```