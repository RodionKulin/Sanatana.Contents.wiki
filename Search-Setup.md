### ElasticSearch Setup
1\. Construct `ElasticSettings<TKey>` settings class. By default it contains predefined settings for content, comment and category entities. 

It also holds connections settings like `NodeUri`, `Login`, `Password` that will be used to establish connection with Basic Authentication.`DefaultIndexName`, `DefaultAnalyzerName` properties will be used to create index for your entities configured. They hold default values that is not required to change unless you need to.

2\. Register all the services with `ElasticSearchAutofacModule<TKey>` module. It will accept `ElasticSettings<TKey>` instance as parameter.

3\. Optionally override default index creation method on `ElasticInitializeQueries<TKey>` to enable custom filters. Only required if you installed any custom filters to your ElasticSearch server. Here is an example to enable russian morphology and russian stop words. 

```csharp
class CustomElasticInitializeQueries<long> : ElasticInitializeQueries<long>{
	public CustomElasticInitializeQueries(
		ElasticSettings<TKey> settings, IElasticClientFactory elasticClientFactory)
		: base(settings, elasticClientFactory)
		{
		}
	protected override AnalysisDescriptor ConfigureAnalysis(AnalysisDescriptor analysis)
	{
		return analysis
			.TokenFilters(tokenfilters => tokenfilters
				.Stop("ru_stopwords",
					stopTokenFilter => stopTokenFilter.StopWords("_russian_"))
				.Stop("en_stopwords",
					stopTokenFilter => stopTokenFilter.StopWords("_english_"))
			)
			.Analyzers(analyzers => analyzers
				.Custom(_settings.DefaultAnalyzerName, customAnalyzer => customAnalyzer
					.CharFilters(new List<string>())
					.Tokenizer("standard")
					.Filters(new List<string>()
					{
						"lowercase",
						"russian_morphology",
						"english_morphology",
						"ru_stopwords",
						"en_stopwords"
					}
				)
			)
		);
	}
}
```

4\. Create ElasticSearch indexes for configured entities. You will need to do this only on first application run. Acquire `IElasticInitializeQueries<TKey>` from DI container and call it's method<br/>
`IElasticInitializeQueries<TKey>.CreateIndex`