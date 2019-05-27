## Underlying base pipeline
Use predefined pipelines of actions to create, update or delete entities including content, comments, categories or images.

Pipelines are defined with use of [Sanatana.Patterns.Pipelines](https://github.com/RodionKulin/Sanatana.Patterns.Pipelines) library that handles sequencial execution of actions, exception handling and optional rollback actions on interruption.


## Pipeline usage
### Namespace location
Pipeline classes are defined under namespaces according to each type:<br/>
Category pipelines to insert, update, delete under<br/>
`Sanatana.Contents.Pipelines.Categories`

Comment pipelines to insert, update, delete under<br/>
`Sanatana.Contents.Pipelines.Comments`

Content pipelines to insert, update, delete under<br/>
`Sanatana.Contents.Pipelines.Contents`

Image upload pipeline under<br/>
`Sanatana.Contents.Pipelines.Images`

### Generic parameters choosing 
Each pipeline has several generic parameters. It allows <br/>
-support of multiple storages with different Id values like MongoDb with `ObjectId` and EntityFramework with `long` Ids; <br/>
-definition of custom derived types from categories, contents, comments required for your application with specific properties and handling actions.

### Generic parameters examples
1)Insert pipeline for default Category<TKey> entity and EntityFramework storage<br/>
```csharp
interface IInsertCategoryPipeline<TKey, TCategory>
    where TKey : struct
    where TCategory : Category<TKey>
```

`TKey` should be `long` when using predefined EntityFramework storage queries.
`TCategory` should be `Category<long>` if you don't need additional properties on the category. In the end resulting in pipeline<br/>
`IInsertCategoryPipeline<long, Category<long>>`


2)Delete pipeline for custom `Comment<TKey>` entity and MongoDb storage<br/>
```csharp
class DeleteCommentPipeline<TKey, TCategory, TContent, TComment>
    where TKey : struct
    where TCategory : Category<TKey>
    where TContent : Content<TKey>
    where TComment : Comment<TKey>
```

`TKey` should be `ObjectId` when using predefined MongoDb storage queries.<br/>
`TCategory` should be `Category<ObjectId>` if you don't need additional properties on the category.<br/>
`TContent` should be `Content<ObjectId>` if you don't need additional properties on the content.<br/>
`TComment` to use custom entity with CommentTitle property should derive from `Comment<ObjectId>`

```csharp
public class MyCustomCommentEntity : Comment<ObjectId>{
	public CommentTitle {get;set;}
}
```

Resulting in pipeline
```csharp
interface IDeleteCommentPipeline<ObjectId, Category<ObjectId>, Content<ObjectId>, MyCustomCommentEntity>
```



>To learn more about generics usage in Sanatana.Contents check out this [link](https://github.com/RodionKulin/Sanatana.Contents/wiki/Generic-parameters-in-services).


### Inject
Inject pipeline using interface for that specific pipeline, so it can be mocked during unit testing in future. Similar to <br/>
```csharp
interface IInsertContentPipeline<TKey, TCategory, TContent>
```


### Edit pipeline flow
To remove, replace or append new actions to the pipeline use `IPipeline<TInput, TOutput>` underlying interface methods. It has multple `Register`, `Remove`, `Replace` methods.


### Execute pipeline
Call execute method providing input model and optional output model, that will be returned by default on success.<br/>
```csharp
Task<TOutput> Execute(TInput inputModel, TOutput outputModel);
```


### Handle results
In case of validation error, the output model will contain error message describing the error.<br/>
In case successful execution of all actions it will return default success result or the model you provided as `TOutput` if it is not null.


### Handle exceptions
By default:<br/>
-Pipeline will catch the exception;<br/>
-Stop execution of actions for next modules;<br/>
-Execute all rollback actions for previous modules;<br/>
-Exceptions in rollback actions will be catched and all rollback actions will be executed;<br/>
-Call the `IPipelineExceptionHandler` passing catched exceptions.<br/>
Default implementation class `RethrowPipelineExceptionHandler` will just rethrow exceptions.


