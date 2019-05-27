### Permission based access control facts
-Pipelines and Selectors check user required permissions before applying any action.

-Permissions to access each Category are defined per user role. 

-All contents and comments will require permissions to access category they belong to.

-There are no built it permissions and all interfaces accept long as permission to check. So you can define custom Enum with permissions specific to your application. Possibly beyond basic create, read, update, delete permissions.

-Permissions are stored as flags in database and compacted to a single long field. So you will have to define them simmilar to following example multiplying each next value by 2.<br/>
`public enum MyCustomPermissions{`<br/>
	`Create = 1,`<br/>
	`Read = 2,`<br/>
	`Update = 4,`<br/>
	`Delete = 8`<br/>
`}`

### Permission related interfaces
Selectors and Pipelines rely on following interfaces to apply permission checks:

-`ICategoryRolePermissionQueries<TKey>`<br/>
Database permission queries. Has a default implementation for each storage type: EntityFrameworkCore and MongoDb.

-`IUserRolesQueries<TKey>`<br/>
Database user role queries. Does not have a default implementation. You will have to create a class implementing this interface to return roles for a user and register it with Dependency Injection.

-`IPermissionSelector<TKey, TCategory>`<br/>
Applies permission checks and filtering of categories. 
