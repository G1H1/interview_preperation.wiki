1. If a DB query is taking 5 sec than how to reduce it (Problem is not on DB end)
*  Missing indexes -> If you are filtering using WHERE, JOIN , ORDER BY and there is no index -> DB scans the entier table (Full table scan). 
Fix : Add proper indexes on frequently filterer columns 

*  Wrong index type
B->Tree : Default (great for equality and range)
Hash: Only equality 
GIN: JSONB/ full-text search 
Composite index: for multi-column filters 

*  SELECT * Problem
Fetching unnecessary columns increases I/O, Memory usage, Network transfer 
Fix: Always select only required columns only

* N + 1 Query problem 
Looping over result and hitting DB again and again  (100 ROWS = 101 QUERIES)
Fix: Use JOINs or eager loading 

* No query plan analysis 
Use : Explain analysis 
Where time is used, Whether index is used, Rows scanned vs returned 

* No Caching 
If data doesn't change frequently than use cache (Redis, Query caching, materialized views) 

* Missing Pagination 
Returning 50,000 rows at once will kill performance always use Paginate 
