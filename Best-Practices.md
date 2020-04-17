### Check constraints on 

From SQL 2016, the `IsJson` function can be used to check that a document is valid JSON (though not that it has all the documents we expect). You should consider adding this as a constraint:

```sql
create table MyDocument
(
    Id nvarchar(200) primary key not null, 
    -- ... other properties...

    [JSON] nvarchar(max) not null 
        constraint CK_BigObject_JSON check (IsJson([JSON]) > 0)
)
```

If you use [Compression](Compression) you can check those too:

```sql
[JSONBlob] varbinary(max) not null 
    constraint CK_BigObjectMixed_JSONBlob check (IsJson(cast(DECOMPRESS([JSONBlob]) as nvarchar(max))) > 0)
```

