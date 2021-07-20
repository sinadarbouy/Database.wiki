## Clustered Index
* Use B-Tree
* Better Use PK (Unique Clustered Index)(Note 4BYTE)
* If possible don't use GUID
* If possible don't use the Combination key (Couse in high workload => Last Page Insert Latch Contention)
* Use Computed Column
* Ever Increase (less Fragmentation)(Less Fragmentation)
* Static Column (Less Locking, Locking, fragmentation)

### How to use
```SQL
CREATE UNIQUE CLUSTERED INDEX IX_ClusterName ON TableName(ColumnName)
```

### Analyse index
```SQL
SELECT 
	page_type_desc,allocated_page_page_id,
	next_page_page_id,previous_page_page_id
FROM sys.dm_db_database_page_allocations
	(
		DB_ID('DatabaseName'),OBJECT_ID('TableName'),
		NULL,NULL,'DETAILED'
	)

sp_HelpIndex 'TableName'
GO
```
Note
```SQL
ALTER TABLE Persons ADD CONSTRAINT PK_Person PRIMARY KEY (ID, LastName)
GO
ALTER TABLE Persons ADD PRIMARY KEY (ID)
GO
ALTER TABLE Persons DROP CONSTRAINT PK_Person
```

## NonClustered Index
B-Tree
Index like The last pages of the book
You can create NonClusterd Index in three ways
Normal
Filtered 
Cover Index