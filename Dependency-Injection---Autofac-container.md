## Choice of DI container
Dependencies are assembled using Autofac. There are predefined Autofac modules to choose from several specific implementations. Like choosing between EntityFrameworkCore or MongoDb storage. You could also register all the interfaces with a Dependency Injection container of your choice looking at Autofac modules and interfaces used there.

## Predefined Autofac modules for existing libraries
-Sanatana.Contents<br/>
`CachingAutofacModule`<br/>
`ContentAutofacModule`<br/>
`FilesAutofacModule`<br/>

-Sanatana.Contents.Database.EntityFrameworkCore<br/>
`EntityFrameworkCoreAutofacModule`

-Sanatana.Contents.Database.MongoDb<br/>
`MongoDbAutofacModule`

-Sanatana.Contents.Files.AmazonS3<br/>
`AmazonS3FilesAutofacModule`<br/>

-Sanatana.Contents.Search.ElasticSearch<br/>
`ElasticSearchAutofacModule`


## Required additional DI registrations
1)If not using ElasticSearch you will need to register NoSearchQueries<> concrete class similar to this Autofac registration. Here ObjectId generic paramter is used alongside MongoDb storage. When using EntityFrameworkCore it would be Long: 

```csharp
builder.RegisterType<NoSearchQueries<ObjectId>>()
    .As<ISearchQueries<ObjectId>>()
    .SingleInstance();
```

2)`IUserRolesQueries<TKey>` interface is required but not implemented by default. You will have to create a class implementing this interface to return roles for a user and register it with Dependency Injection.
