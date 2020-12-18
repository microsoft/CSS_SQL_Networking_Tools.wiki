# 0810 ODBC Driver Install Checking

In this topic, we work backwards from the ODBC Administrator to show where the settings are kept.  

### ODBC administrator and Sample ODBC Connection Strings

There are two copies of the ODBC Administrator on 64-bit systems, one for 64-bit applications and one for 32-bit applications:
```
Start | Run | ODBCAD32.EXE                              or C:\WINDOWS\SYSTEM32\ODBCAD32.EXE
Start | Run | C:\WINDOWS\SYSWOW64\ODBCAD32.EXE          32-bit driver test on 64-bit Windows
```
![ODBC Data Source Administrator](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/ODBCAD32_DSN.png)

ODBC connections can use Data Source Names (DSNs) or they can be DSN-less, as the examples below show:
```
driver={sql server};server=sqlprod01;database=northwind;trusted_connection=yes
dsn=userdsn1
dsn=test;uid=sa;pwd=xxxx
```
The first connection string explicitly specifies the driver name, the server name, the database name, and whether using integrated security (trusted_connection). This is a DSN-less connection. The second and third connection strings use a DSN, which is an encapsulation of these items that are stored in the registry. The user name and password cannot be stored in the DSN and must be specified explicitly.
	
A Data Source Name is a short-cut for applications to load the driver, providing a level of indirection. By using a DSN, you could change the server or database or even database type the application connects to without changing the application.

### ODBC Administrator Drivers and Registry

A good first test is to see if the driver shows in the ODBC Administrator. Here are some 64-bit and 32-bit drivers:

![64-bit Drivers](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/ODBCAD32_64bit_Drivers.png)
![32-bit Drivers](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/ODBCAD32_32bit_Drivers.png)

Driver and DSN information are stored in the registry:

![ODBC registry overview](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/REDEDIT_ODBC_Overview.png)

Note: on 64-bit machines, 32-bit DSN and driver information is stored under the Wow6432Node. System DSNs are stored under HKEY_LOCAL_MACHINE and User DSNs are stored under HKEY_CURRENT_USER.
```
HKEY_LOCAL_MACHINE\SOFTWARE\ODBC
HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\ODBC
HKEY_CURRENT_USER\Software\ODBC
HKEY_CURRENT_USER\Software\Wow6432Node\ODBC
```

