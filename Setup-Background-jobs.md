### Launch
There are two services to launch as background jobs. They share the same `IContentRegularJob` interface with single `Execute` method. It is a responsibility of your application to<br/>
-Register regular job services in DI container;<br/>
-Acquire from DI container and launch using mechanism suitable for background services in your application.

### Predefined background jobs
1)`IndexFutureContentJob<TKey, TContent>`<br/>
By default Content pipelines do not add entity to search index if PublishDate is in future. This service will check PublishDates of existing Content in database and add it to search index. For each Content type it is required to launch a new job specifying different entity type as generic parameter in concrete class 
```csharp
class IndexFutureContentJob<TKey, TContent>
```

2)`RemoveTempFilesJob`<br/>
Will check all `FilePathProvider` settings present in DI container if they have `FilePathProvider.RemoveFilesAfterAge` property set. All files with age greater than `RemoveFilesAfterAge` will be removed.
