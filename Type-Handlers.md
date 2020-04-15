Type Handlers are used to help Nevermore when mapping data between SQL result sets/parameters and CLR types. 

> When your data is stored in the `JSON` blob, it's serialized with `Newtonsoft.Json`, so controlling how it's serialized or mapping it to different types is easy - just write a `JsonConverter` and register it with the `JsonSerializerSettings` on `RelationalStoreConfiguration`. You only need a Type Handler for data that's stored in a column, or data you're using as parameters to queries. 

Nevermore natively knows how to deal with most standard types: ints and strings, datetimes, and even enums. 

For other types, you can register an `ITypeHandler`. For example, suppose we want to store a `Uri`. Here's a type handler:

```csharp
public class UriTypeHandler : ITypeHandler
{
    public bool CanConvert(Type objectType)
    {
        return objectType == typeof(Uri);
    }

    public object ReadDatabase(DbDataReader reader, int columnIndex)
    {
        if (reader.IsDBNull(columnIndex))
            return default(Uri);
        var text = reader.GetString(columnIndex);
        return new Uri(text);
    }

    public void WriteDatabase(DbParameter parameter, object value)
    {
        parameter.DbType = DbType.String;
        parameter.Value = ((Uri) value)?.ToString();
    }
}
```

When reading, you're given the `DbDataReader`, and the index of the column that you should read from. This allows you to use whichever method on `DbDataReader` makes the most sense to you. 

When writing, you're given the `DbParameter`. You should set the value on the `DbParameter`, and also set the `DbType`. 

You can optionally add a `Priority` to your type handler. This allows you to provide handlers for specific types, with a fallback for unmapped types. For example, you might add support for a handler that knows how to store all `IFormattable` types, but set it with a higher priority number so it runs last (Priority 0 means first, Priority 1 second, etc.)