### Autofac caching module
Autofac module `CachingAutofacModule` registers basic cache services and fully cached queries services for specific entities:
-Categories
-CategoryRolePermissions


### Predefined concrete caching classes
There are cached queries services that can be used with known limited amount of data for all entities:<br/>
`CategoryFullyCachedQueries<TKey, TCategory>`<br/>
`CommentFullyCachedQueries<TKey, TContent, TComment>`<br/>
`ContentFullyCachedQueries<TKey, TContent>`<br/>
`CategoryRolePermissionFullyCachedQueries<TKey>`

Those services implement the same data access interfaces as database queries and use decorator pattern to encapsulate database calls and caching.


### Basic cache services
Basic cache services can be used to extend or write your own caching layer. There are 3 main services and several utility internal caching services.

1\. `IQueryCache`<br/>
Service is used to make cached queries. Optionally allows to provide IDataChangeNotifier dependency entities to subscribe on their changes. 

2\. `UrnId`<br/>
Uniform Resource Name generator helper class to produce cache string key from:<br/>
-entity class name<br/>
-entity id value<br/>
-list of values describing entity

3\. `ICacheProvider`<br/>
Service implements CRUD operations for cache. Main use case is to remove specific cache keys or fully clear cache.

4\. `IDataChangeNotifier`<br/>
Service that uses SqlDependency change tracker built into MSSQL that will notify on changes in the target table or a similar MongoDb mechanism. The easiest way to produce an instance is from `IQueryCache.GetDataChangeNotifier<T>` method.

There are several other infrastructure interfaces that you won't be using directly unless you want to change the internals:<br/>
-`IDataChangeNotifierFactory`<br/>
-`IDataChangeNotifiersRegistry`
