### Commands and Queries
`ISearchQueries<TKey>` interface is used for search index CRUD operations. Pipelines by default use this interface to modify search index.

To make search queries use `ISearchQueries<TKey>.FindByInput` method. It allows to:<br/>
-pick entity types to search;<br/>
-optionally filter entities by the properties stored in search index;<br/>
-enable highliting of found text in results;<br/>
-select the page.

Example query to search among categories and content that has included content ids looks like this:<br/>
```csharp
elasticSearchQueriesInstance.FindByInput(new SearchParams
{
	Input = "get me what i'm looking for",
	Page = 1,
	PageSize = 20,
	Highlight = true,
	TypesToSearch = new List<EntitySearchParams>
	{
		new EntitySearchParams<ContentIndexed<long>>()
			.Filter(x => _insertedIds.Contains(x.ContentId)),
		new EntitySearchParams<CategoryIndexed<long>>()
	}
});
```

