Chunked Approach:

Query the database and fetch rows in chunks to manage memory usage.
Hash each row individually and update an overall hash incrementally.
Row String Conversion:

Convert rows into a consistent string representation with a delimiter (e.g., "|").
Database-Side Optimization:

Leverage database-specific hashing (e.g., HASHROW) to offload row-level hashing to the database.
Final Aggregation:

Combine individual row hashes into a single overall hash using an incremental hashing algorithm like SHA-256.


Connection and Query:

Connect to the database and fetch rows in chunks.
Use a consistent column order in the SQL query.
Row Processing:

Convert each row into a string representation with a delimiter (e.g., |).
Compute the row’s SHA-256 hash.
Table Hash Update:

Use the digest of each row’s hash to update the overall table hash.
Chunking:

Fetch rows in small chunks (e.g., 1000 rows at a time) to minimize memory usage.
Finalize:

Return the overall table hash once all rows are processed.