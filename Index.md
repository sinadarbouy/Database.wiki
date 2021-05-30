## Clustered Index
Use B-Tree

### Analyse index
```SQL
SELECT 
	page_type_desc,allocated_page_page_id,
	next_page_page_id,previous_page_page_id
FROM sys.dm_db_database_page_allocations
	(
		DB_ID('DataBaseName'),OBJECT_ID('TableName'),
		NULL,NULL,'DETAILED'
	)

sp_HelpIndex 'TableName'
GO
```
