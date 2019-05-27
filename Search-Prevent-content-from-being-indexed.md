### Prevent content from being indexed
There are several approaches to excluding content from search engine:<br/>

1)Add all entities to search index, but exclude specific instances from results.<br/>
To achive this, filter search results by some property. Like filtering by `PublishedDate` to make sure it is in the past and was already published;

2)Do not add some entity type by removing related actions from pipelines you are using.<br/>
For example remove `UpdateContentSearch` module from `InsertContentPipeline<TKey, TCategory, TContent>` pipeline.
`pipeline.Remove(UpdateContentSearch);`
`pipeline.Execute(inputModel);`

3)Exclude only specific instances from search index by setting entity parameter `NeverIndex`<br/>
`Category<TKey>.NeverIndex = false;`<br/>
`Content<TKey>.NeverIndex = false;`<br/>
`Comment<TKey>.NeverIndex = false;`<br/>

When resumed back to `true`, the usual rules will be applied and entity will be indexed during next Insert or Update pipeline execution.
