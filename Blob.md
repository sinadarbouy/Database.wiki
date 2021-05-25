# Blob
### **Blob in a DBMS context:**
a large object data type in the database can store a large chunk of data such as Video, music, document, etc...
### storage methods:
* Store inside of database(Save Varbinary)
* Store out of the database(Save Path)
* Store Both in and out of the database(FileStream or FileTable)
## Basic
### How to read a file as binary(OPENROWSET)
```SQL
SELECT * FROM OPENROWSET
(
    BULK N'C:\Temp\Test.png', SINGLE_BLOB
) AS DATA
```
### Create a table for store blob in the database
```SQL
CREATE TABLE Document1
(
	ID INT PRIMARY KEY,
	Title NVARCHAR(100),
	Doc VARBINARY(MAX)
)# 
```
### Store a picture in the database with OpenRowSet
```SQL
INSERT INTO Document(ID,Title,Doc)  
	SELECT 1,'doc1' ,*
	FROM OPENROWSET
	(
		BULK N'C:\Temp\test.png', SINGLE_BLOB
	) as data
```
### Create a table to store the path of the blob in the database
```SQL
CREATE TABLE Document2
(
	ID INT PRIMARY KEY,
	Title NVARCHAR(100),
	doc NVARCHAR(200)
)
```
### Store path of a picture in the database
```SQL
INSERT INTO Document2(ID,Title,doc) VALUES 
	(1,'doc1','C:\Temp\test.png')
```

## Intermediate (Use FILESTREAM)
### [Enabling FILESTREAM](https://docs.microsoft.com/en-us/sql/relational-databases/blob/enable-and-configure-filestream?view=sql-server-ver15#:~:text=Right%2Dclick%20the%20instance%2C%20and,file%20I%2FO%20streaming%20access.)
### Service Level:
1. Open SQL Server Configuration Manager.
1. Open SQL Server Services.
1. Right-click the instance of SQL Server then click Properties.
1. click the FILESTREAM tab.
1. Select the Enable FILESTREAM for Transact-SQL access.
1. If you want to read and write FILESTREAM data from Windows, click Enable FILESTREAM for file I/O streaming access. Enter the name of the Windows share in the Windows Share Name box.
1. If remote clients must access the FILESTREAM data that is stored on this share, select Allow remote clients to have streaming access to FILESTREAM data.
1. Click Apply.
<img alt="Enabling FILESTREAM in SQL Server Configuration Manager." src="https://darbouy.ir/images/Blog/Database/dbms/blob/EnablingFILESTREAM.png" width="350" height="450">

### Instance level:
```SQL

SP_CONFIGURE 'show advanced options ',1
RECONFIGURE
/*
-- 
0:Disable 
1:Transact SQL Access  
2:Full Acess Enabled
*/
SP_CONFIGURE 'filestream access level',2  
RECONFIGURE
```
### Add FileStream When Creating DataBase
```SQL
CREATE DATABASE TestDB
ON PRIMARY 
(
	NAME = TestDB,FILENAME = 'C:\Temp\TestDB.mdf'
),
FILEGROUP TestDB_FS_FG CONTAINS FILESTREAM
(
	NAME = TestDB_FS_FG,FILENAME ='C:\Temp\TestDB_FS_FG'
)
LOG ON 
(
        NAME = TestDB_Log,FILENAME = 'C:\Temp\TestDB_Log.ldf'
)
GO
```
### Add FileStream after Creating DataBase
```SQL
ALTER DATABASE TestDB ADD 
	FILEGROUP TestDB_FS_FG  CONTAINS FILESTREAM
GO
ALTER DATABASE TestDB ADD FILE
(
	NAME = TestDB_FS_FG,FILENAME ='C:\Temp\TestDB_FSG'
) TO FILEGROUP TestDB_FS_FG

```
### Note
You can see Database files
```SQL
SELECT * FROM sys.database_files
```
You can see Database filegroups
```SQL
SELECT * FROM SYS.filegroups
```
### Create a table for using Filestream
```SQL
CREATE TABLE TestTable
(
	FileID  UNIQUEIDENTIFIER NOT NULL ROWGUIDCOL UNIQUE DEFAULT(NEWSEQUENTIALID()),
	Title	NVARCHAR(255) NOT NULL,
	Doc	VARBINARY(MAX) FILESTREAM NULL
)    
ON [PRIMARY] FILESTREAM_ON TestDB_FS_FG  
```
### Note
You can see the Path of files 
```SQL
SELECT FILEID,Title,doc.PathName() FROM TestTable
```
