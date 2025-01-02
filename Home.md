Chunked Approach:

Query the database and fetch rows in chunks to manage memory usage.
Hash each row individually and update an overall hash incrementally.
Row String Conversion:

Convert rows into a consistent string representation with a delimiter (e.g., "|").
Database-Side Optimization:

Leverage database-specific hashing (e.g., HASHROW) to offload row-level hashing to the database.
Final Aggregation:

Combine individual row hashes into a single overall hash using an incremental hashing algorithm like SHA-256.