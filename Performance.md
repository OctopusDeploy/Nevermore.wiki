This page has tips for getting better performance out of Nevermore. 

1. Nevermore 12+ is generally faster for most queries, and with larger documents, uses much less memory. 

If time spent reading and writing JSON from the database and transferring it over the network between the application and SQL Server is a concern, consider enabling [compression](Compression). This makes a very big difference in bandwidth-constrained environments, especially for larger documents. 

Nevermore uses JSON.NET by default. You could instead use the `System.Text.Json` serializer, which seems to use less memory. You can do this by setting your own `IDocumentSerializer` on the store configuration. However, `System.Text.Json` makes the assumption that everything you do is in UTF-8, which isn't the case in SQL Server, so you might waste time converting anyway. 