# Determine If I Am Connected to SQL Server using Kerberos Authentication

This is the basic query to determine your authentication type:  
```
select auth_scheme from sys.dm_exec_connections where session_id=@@SPID
```