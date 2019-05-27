### Entity auto naming service
`IEntitiesDatabaseNameMapping` interface provides default name from entity type when mapping to database. It is used in 2 places:

1\. MongoDb storage to choose collection name for new entity.
Can override this behavior in `ContentMongoDbContext.GetCollection<TDocument>()` method.

2\. Permisions to access categories are stored in a single table for all types of categories
`PermissionSelector<TKey, TCategory>`

To override auto naming you can inject different implementation of `IEntitiesDatabaseNameMapping` and choose category type names differently.
