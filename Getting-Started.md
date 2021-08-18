# Overall Structure

Dapper.Wrappers provides 3 different classes of objects:

- *Query Formatters:* The query formatters provide RDBMS-specific formatting functions. Currently, two RDBMSs are supported: SQL Server and PostgreSQL. By default, the SQL Server formatter is configured by the dependency injection helpers, but this can be overridden. See the [Dependency Injection](#dependency-injection) section for more details on how to configure this.
- *Query Context:* A [`QueryContext`](https://github.com/bskeen/Dapper.Wrappers/blob/main/src/Dapper.Wrappers/QueryContext.cs) is used to add queries and variables to the current batch of SQL, and execute the queries using Dapper. Transactions are used when running the batch of queries, and are automatically committed when the batch is complete. The functions on the generators all require a context to be passed as the first argument.
- *Query Generators:* The query generators are designed to allow you to declare what operations are permitted in a query, along with the query pieces that will be added for each operation. To add a query to the context, the appropriate add method should be called. These take as arguments the `QueryContext` that will be updated with the query and relevant variables, along with which operations are needed (and the corresponding parameters). For more details on how this works, see the [[Building Generators]] page.

# Setting up Dependency Injection

Dapper.Wrappers provides extension methods to easily integrate with .Net Core/.Net 5 dependency injection. If you choose to use a different dependency injection framework with your app, you can skip to the [Custom Dependency Injection](#custom-dependency-injection) section.

## .Net Core/.Net 5 Dependency Injection

In your `Startup` class, add the following `using` statement:

```csharp
using Dapper.Wrappers.DependencyInjection;
```

This should make available some `IServiceCollection` extensions to allow you to register the types necessary for using Dapper.Wrappers. In your `ConfigureServices` method, you can add these lines:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    ...

    services.AddDapperWrappers();

    ...
}
```

This will configure by default the `SqlServerQueryFormatter` to be used by the Query Generators, and the default `QueryContext`. To override these settings, you can include an `Action` that changes these options:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    ...

    services.AddDapperWrappers(dwOptions =>
    {
        dwOptions.DatabaseEngine = SupportedDatabases.PostgreSQL;
        dwOptions.QueryContextType = typeof(MyCustomQueryContext);
        dwOptions.DbConnectionType = typeof(NpgsqlConnection);
    });

    ...
}
```

## Custom Dependency Injection