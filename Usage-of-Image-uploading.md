### IUploadImagePipeline
`IUploadImagePipeline` pipeline can be used to download, format and resize image. Possibly create several files with different sizes and formats. It requires `FilePathProvider` for each image path template to be present in Dependency Injection container.


### FilePathProvider usage
`FilePathProvider` is responsible for constructing relative file paths used to <br/>
-serve file on url;<br/>
-store in file system.

`FilePathProvider` includes several segments to create full path from<br/>
`{BaseUrl}/{RelativePathFormat}/{NameFormat}`

1. BaseUrl<br/>
Url domain and optional starting path. <br/>
Used only to serve on web.

2. RelativePath<br/>
Relative directory containing file.<br/>
Used to serve on web and store in file storage.

3. Name<br/>
Name and extension of the file. <br/>
Used to serve on web and store in file storage.


> Base directory to store files in file system is configured in constructor parameters of `IFileStorage` concrete classes.


### Parameters
1. `int FilePathProviderId`<br/>
Identifier used to get desired `FilePathProvider`.<br/>
For example user avatar images should have a `FilePathProvider` different from post illustrations `FilePathProvider`.

2. `string BaseUrl`<br/>
Domain of the site that is hosting the file and optionally url path following it.<br/>
Example:<br/>
`"mywebsite.com/images"`<br/>
`"https://s3.eu-west-1.amazonaws.com/my-awesome-bucket-name/assets"`

3. `string RelativePathFormat`<br/>
Format string to create relative path for file directory. Default is `{0}` that will just put the directory name. 
Number of formatting arguments can be any. You will have to supply the same number of parameters when uploading the image with `ImageDestinationParams.RelativePathArgs` array.<br/>
Example:<br/>
`"{0}" `<br/>
`"{0}/{1}/{2}/{3}" `<br/>
`"large/{0}"`

4. `string NameFormat`<br/>
Format string to create file name. Default is `{0}` that will just put the file name. Number of formatting arguments should not exceed one.<br/>
Example:<br/>
`"{0}"` <br/>
`"{0}.png"`

5. `RemoveFilesAfterAge`<br/>
TimeSpan used by `RemoveTempFilesJob` to clear files older than provided duration. Default value is null that will not clear any files.


### Methods
`GetRootPath()`<br/>
Returns `RelativePathFormat` with all arguments relaplaced with empty string.

`GetPath(params string[] directoryFormatArgs)`<br/>
Returns relative path to directory holding the file. That is built from `RelativePathFormat` with provided `directoryFormatArgs`.

`GetPathAndName(params string[] directoryAndNameFormatArgs)`<br/>
Returns relative path to file. That is built from `RelativePathFormat` and `NameFormat` with provided `directoryAndNameFormatArgs`.