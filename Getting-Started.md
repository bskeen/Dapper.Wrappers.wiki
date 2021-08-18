# Overall Structure

Dapper.Wrappers provides 3 different classes of objects:

- *Query Formatters:* The query formatters provide RDBMS-specific formatting functions. Currently, two RDBMSs are supported: SQL Server and PostgreSQL. By default, the SQL Server formatter is configured by the dependency injection helpers, but this can be overridden. See the [Dependency Injection](#dependency-injection) section for more details on how to configure this.
- *Query Context:* A [`QueryContext`](https://github.com/bskeen/Dapper.Wrappers/blob/main/src/Dapper.Wrappers/QueryContext.cs) is used to add queries and variables to the current batch of SQL, and execute the queries using Dapper. Transactions are used when 

Dapper.Wrappers easily integrates with .Net Core/.Net 5 dependency injection. If you choose to use a different dependency injection framework with your app, you can skip to the [Custom Dependency Injection](#custom-dependency-injection) section.

# .Net Core/.Net 5 Dependency Injection

# Custom Dependency Injection