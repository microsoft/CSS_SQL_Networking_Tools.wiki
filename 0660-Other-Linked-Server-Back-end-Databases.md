# 0660 Other Linked Server Back end Databases

### 0660.1 Is this the correct workflow?
Does the issue only affect database connections, or does it affect web and file share connections, too?

**0660.1.1 Typical Error Messages**  
* Cannot generate SSPI Context
* Login failed for user '(null)'
* Login failed for user 'NT AUTHORITY\ANONYMOUS LOGON'

Note: Errors connecting to or authenticating to Windows Azure SQL Database are handled by the SQL Azure support team.

**0660.1.1 Is there a better workflow?**  
* If the issue is intermittent and not consistent, use [[0300 Intermittent or Periodic Network Issue, including connection timeouts|0300 Intermittent or Periodic Network Issue]].
* Does the issue happen with a simple client-server connection? If yes, use [[0400 Consistent Authentication Issue]].
* Is the error a connection timeout or other network failure? If yes, use one of the networking workflows.

### 0660.2 Moving Parts
The initial goal is to try to isolate whether either or both the SQL Servers is not accepting Kerberos credentials. If there are problems after that, we have additional troubleshooting steps.

Here is the conceptual diagram of Kerberos delegation.

![Linked Server to Oracle](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/LinkedServerOracle.png)

### 0660.3 Pre-Work

**0660.3.1 Please perform the initial data collection and narrowing steps:**

[[0100 Initial Data Collection and Scoping Questions]]

This will help get a macro perspective of the scope of an issue, such as whether the issue affects multiple computers or just one, or whether only those computers in a specific data center are facing issues. This can help focus the troubleshooting steps. It will also make you prepared for discussing the issue with Microsoft Support should you choose to do so.

### 0660.4 The Provider does not appear in the list of Linked Server Providers.
There are a number of causes for this:

0660.4.1 If it is a built-in Provider, such as Jet or the Microsoft provider for Oracle, then these providers are 32-bit only and will only show in 32-bit versions of SQL Server. They will not show in 64-bit versions. This is By Design. You should choose a different Provider, e.g. Oracle's 64-bit Provider. As a last resort, the 64-bit SQL can do a linked server connection to a 32-bit SQL Server that uses the 32-bit-only Provider, it is not recommended if there is any other solution.

0660.4.2 If it is a provider that does not ship with Windows, validate that it has been installed correctly (UDL file) and that it's processor architecture (32-bit or 64-bit) matches the SQL Server's.

0660.4.3 Validate that the SQL Server being connected to via SSMS is running on the machine you installed the Provider on. e.g. If the SQL Server is in a Cluster, make sure the provider is installed on ALL cluster nodes and that it is installed on the current active node especially. Even if not a cluster, check whether the connection string could accidentaly be pointing to the wrong SQL Server; many installations have similar names, e.g. SQLPROD03 and SQLPROD04.

