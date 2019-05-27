### Motivation
Most of the interfaces and concrete classes have generic parameters that serve two main purposes:<br/>
1)Support of different Id types depending from storage chosen. <br/>
For MongoDb it should be ObjectId.<br/>
For EntityFrameworkCore it should be Long.

2)Reuse of services for new entity types derived from base types:<br/>
`Category<TKey>` <br/>
`Content<TKey>` <br/>
`Comment<TKey>` <br/>

Database queries have a generic parameter that is used to map derived entities to separate database tables. For example, resolving interface `ICategoryQueries<TKey, TCategory>` with default `Category<long>` or derived entity `MyCustomCategory<long>` will query different database tables.

Some services have multiple entity types as generic parameters like
`ICommentPipelineBase<TKey, TCategory, TContent, TComment>`

TKey sets the type of the Id used in all entities;<br/>
TCategory, TContent, TComment types are used to resolve dependent database queries interfaces like `ICategoryQueries<TKey, TCategory>` mentioned above.

### DI container support 
When using predefined Autofac modules, existing services are registered with generics support. Meaning that you do not have to specify the generic parameters during registration and can resolve interfaces with required generic parameters out of the box.

When using other DI containers that do not have generics support you might need to register concrete classes for each generic combination that you require.
