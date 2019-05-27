### Default configuration
EntityFrameworkCore uses `ContentsDbContext` to configure default entities out of the box:<br/>
`Category<long>`<br/>
`Content<long>`<br/>
`Comment<long>`<br/>
`CategoryRolePermission<long>`


### Extend defaults
To add custom entities into EntityFrameworkCore model or to change mapping for entities.

1. Create a new `DbContext` derived from `ContentsDbContext`.

2. Override `DbContext.OnModelCreating` method to provide configuration using `ModelBuilder`.

```csharp
public class TicketDbContext : ContentsDbContext
{
	public TicketDbContext(SqlConnectionSettings connectionSettings)
		: base(connectionSettings){}

	protected override void OnModelCreating(ModelBuilder modelBuilder)
	{
		modelBuilder.ApplyConfiguration(new CategoryEntityConfiguration(_connectionSettings));
		modelBuilder.ApplyConfiguration(new CategoryRolePermissionEntityConfiguration(_connectionSettings));
	   
		modelBuilder.Ignore<Comment<long>>();
		modelBuilder.Ignore<Content<long>>();

		modelBuilder.ApplyConfiguration(new TicketCommentEntityConfiguration(_connectionSettings));
		modelBuilder.ApplyConfiguration(new TicketEntityConfiguration(_connectionSettings));

	}
}
```

3. Create new `IContentsDbContextFactory` that will return new `DbContext`

```csharp
public class TicketDbContextFactory : ContentsDbContextFactory
{
	public TicketDbContextFactory(SqlConnectionSettings connectionSettings)
		: base(connectionSettings){}

	public override ContentsDbContext GetDbContext()
	{
		return new TicketDbContext(_connectionSettings);
	}
}
```

4. Register new Factory in DI container.<br/>
```csharp
builder.RegisterType<TicketDbContextFactory>().As<IContentsDbContextFactory>().SingleInstance();
```