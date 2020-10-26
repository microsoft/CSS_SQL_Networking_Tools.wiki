# Determine If I Am Connected to SQL Server using Kerberos Authentication

This is the basic query to determine your authentication type:  
```
select auth_scheme from sys.dm_exec_connections where session_id=@@SPID
```

You must **run this on a client machine** and not on the SQL Server you are testing, otherwise it will come back as NTLM even if Kerberos is properly configured. This is due to per-server SID anti-spoofing added in Windows 2008, which makes all local connections use NTLM regardless of whether Kerberos is available.

You can run this interactively from SQL Server Management Studio.

You can run this from the command-line from SQLCMD:
```
C:\Temp>sqlcmd -S SQLProd01 -E -Q "select auth_scheme from sys.dm_exec_connections where session_id=@@SPID"
auth_scheme
----------------------------------------
NTLM

(1 rows affected)
```

