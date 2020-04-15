This page has tips for getting better performance out of Nevermore. 

1. Nevermore 12+ is generally faster for most queries, and with larger documents, uses much less memory. 
2. Consider enabling [compression](Compression). This makes a very big difference in bandwidth-constrained environments, especially for larger documents. 
3. Use the `System.Text.Json` serializer rather than the `Newtonsoft.Json` serializer. 