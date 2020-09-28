# 0200 Consistent Network Issue

These errors are consistent and repeatable every time. They point to a configuration issue of some sort, such as SQL Server does not have TCP enabled or a firewall is blocking the connection. They do not include any text regarding SSPI or user errors, which would be an authentication error.

### 0200.1 Typical Error Messages

* Communication link failure.
* General Network Error.
* The specified network name is unreachable.
* SQL Server does not exist or access denied. (this can also be an authentication error)

### 0200.2 Moving Parts

The initial goal is to try to isolate which of the moving parts is causing the problem.

![Moving Parts](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/MovingParts.png)

### 0200.3 Pre-Work

Please perform the initial data collection and narrowing steps: [[0100 Initial Data Collection and Scoping Questions]]. This will help get a macro perspective of the scope of an issue, such as whether the issue affects multiple computers or just one, or whether only those computers in a specific data center are facing issues. This can help focus the troubleshooting steps. It will also make you prepared for discussing the issue with Microsoft Support should you choose to do so.

### 0200.4 Isolation Shortcuts

These steps will help to divide the troubleshooting into a focused area:

* Client: Application, connection string, driver (lacking TLS 1.2), SQL alias (64/32 bit), HOSTS file, bad DNS suffix (full name connects, short name fails).
* SQL Server: Database engine, enabled protocols, firewall.
* Network: DNS alias, gateway, router, firewall.

**0200.4.1** Can you connect to the SQL Server locally using SQL Server Management Studio and TCP? e.g. tcp:SQLPROD01.CONTOSO.COM,1433  
Note: **tcp** must be **lower case** when added before the server name.  
**YES** = SQL is okay. Problem area = firewall, network, or client.  
**NO** = Try section 0200.5.1 SQL Server Service.




