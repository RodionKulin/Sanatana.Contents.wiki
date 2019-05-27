### MongoDb configuration
MongoDb settings are configured in two classes:<br/>
1\. `MongoDbConnectionSettings` holding connection string parameters.

2\. `ContentMongoDbContext` that performes:<br/>
-`MongoClient` initialization using `MongoDbConnectionSettings`;<br/>
-MongoDb conventions configuration;<br/>
-Maping of built-in entities.
