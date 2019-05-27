### Command and Queries
`ISearchQueries<TKey>` interface is used for search index CRUD operations. Pipelines by default use this interface to modify search index.

To make search queries use `ISearchQueries<TKey>.FindByInput` method. It allows to:<br/>
-pick entity types to search;<br/>
-optionally filter entities by the properties stored in search index;<br/>
-enable highliting of found text in results;<br/>
-select the page.

Example query to search among categories and content that has included content ids looks like this:<br/>
`elasticSearchQueriesInstance.FindByInput(new SearchParams`<br/>
`{`<br/>
	`Input = "get me what i'm looking for",`<br/>
	`Page = 1,`<br/>
	`PageSize = 20,`<br/>
	`Highlight = true,`<br/>
	`TypesToSearch = new List<EntitySearchParams>`<br/>
	`{`<br/>
		`new EntitySearchParams<ContentIndexed<long>>()`<br/>
			`.Filter(x => _insertedIds.Contains(x.ContentId)),`<br/>
		`new EntitySearchParams<CategoryIndexed<long>>()`<br/>
	`}`<br/>
`});`


