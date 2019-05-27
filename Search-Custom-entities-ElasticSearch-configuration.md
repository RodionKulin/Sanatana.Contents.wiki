### ElasticSearch Autofac module
Autofac module `ElasticSearchAutofacModule<TKey>` registers implementation for `ISearchQueries<TKey>` interface that encapsulates commands and queries to ElasticSearch. `ElasticSettings<TKey>` is passed with connection and index configuration when creating a Autofac module.

### Default ElasticSearch configuration
By default `ElasticSettings<TKey>` includes support for only 3 base types:<br/>
-`Category<TKey>`<br/>
-`Content<TKey>`<br/>
-`Comment<TKey>`

When saved to search index they are mapped to `IElasticSearchable` that has search specific properties:<br/>
-`CategoryIndexed<TKey>`<br/>
-`ContentIndexed<TKey>`<br/>
-`CommentIndexed<TKey>`


### Custom entity support steps
To introduce search settings for a custom type you will need to follow these steps. For example we will use entity<br/>
```csharp
class Ticket : Content<long>
{
    public string Solution { get; set; }
}
```

1\. Create a new class implementing `IElasticSearchable`.

```csharp
class TicketIndexed : IElasticSearchable
{
    public string ElasticTypeName { get; set; } = "ticket";
    public CompletionField Suggest { get; set; }
    public string AllText { get; }
}
```

2\. Create class `ElasticEntitySettings<TEntity, TIndex>` with ElasticSearch and Automapper settings. You can inherit and override methods simillar to `ContentElasticSettings<TKey>` or use lambda expressions approach without creating new class:

```csharp
var ticketElasticEntitySettings = new ElasticEntitySettings<Ticket, TicketIndexed>{
	IdProperty = ticket => ticket.ContentId,
	FieldTypeMappings => (MappingsDescriptor mappings) => mappings.Map<ContentIndexed<TKey>>(map => map
		.AllField(allField => allField
		.Enabled(false)
		)
		.Dynamic(false)
		.Properties(properties => properties
			.Completion(field => field
				.Name(p => p.Suggest)
				.Analyzer(defaultAnalyzer)
			)
			.Text(field => field
				.Name(name => name.AllText)
				.Analyzer(defaultAnalyzer)
				.Index(true)
			)
			.Text(field => field
				.Name(name => name.Title)
				.Analyzer(defaultAnalyzer)
				.Boost(3)
				.Index(false)
				.CopyTo(copy => copy.Field(f => f.AllText))
			)
			.Text(field => field
				.Name(name => name.Solution)
				.Analyzer(defaultAnalyzer)
				.Boost(2)
				.Index(false)
				.CopyTo(copy => copy.Field(f => f.AllText))
			)
			.Text(field => field
				.Name(name => name.FullText)
				.Analyzer(defaultAnalyzer)
				.Boost(2)
				.Index(false)
				.CopyTo(copy => copy.Field(f => f.AllText))
			)
			.Keyword(field => field
				.Name(name => name.ElasticTypeName)
				.Index(false)
			)
			.Keyword(field => field
				.Name(name => name.ContentId)
				.Index(true)
			)
		)
	);
	AutomapReverse => mapping => mapping
		.ForMember(target => target.Solution, conf => conf.MapFrom(
			source => HtmlTagRemover.StripHtml(source.Solution ?? string.Empty)))
		.ForMember(target => target.FullText, conf => conf.MapFrom(
			source => HtmlTagRemover.StripHtml(source.FullText ?? string.Empty)))
		.ForMember(target => target.Suggest, conf => conf.MapFrom(
			source => new CompletionField
			{
				Input = new List<string>((source.Title ?? string.Empty).Split(' '))
				{
					source.Title
				},
				Weight = source.ViewsCount
			})
		);
	}
}
```

As you can see there is an Automapper configuration setup to convert back and forth from `TicketIndexed` entity. So it is not neccesery to inherit the `Ticket` entity. You could just have a subset of fields on `IElasticSearchable` concrete class and map only them.

3\. Include `ticketElasticEntitySettings` instance of `ElasticEntitySettings<Ticket, TicketIndexed>` inside `ElasticSettings.EntitySettings` property before passing to `ElasticSearchAutofacModule<TKey>` Autofac module.
