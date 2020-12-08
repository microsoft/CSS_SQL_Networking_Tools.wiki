# 0800 Driver Install Checking

Note: Driver installation issues are generally the responsibility of the vendor. However, there are some things that you can check on Windows.

Drivers are physically represented on the hard drive as DLLs. Applications need to know how to find the appropriate DLL and load it into the process space. Both ODBC and OLE DB use the registry to locate the Driver or Provider to load into memory.

In the case of ODBC, it is loaded via the ODBC Driver Manager. This is a shim DLL that provides two functions:  
* Loading the Driver DLL into memory via the LoadLibrary Win32 API.
* Providing a generic tracing facility. Once the driver has loaded into memory, the ODBC Driver Manager proxies the calls between the application and the driver. This proxy functionality is what allows for the tracing functionality. For performance and other reasons, this trace is not recommended.

In the case of OLE DB, it is loaded via COM APIs, such as CoCreateInstance (C++) or CreateObject (VBA/VBScript).

For .NET Providers, the DLLs are loaded from the Global Assembly Cache (typical), or from the application directory, according to .NET search rules. The registry is not used.

There are also .NET Providers for ODBC Drivers and OLE DB Providers, and once the .NET Provider DLLs are loaded, they follow the ODBC or OLE DB rules for loading the actual driver or Provider DLLs.

PROCMON, from www.sysinternals.com, can be used to trace the install or load and may indicate if any DLL or registry keys are missing or have permissions issues. Note: When tracing 32-bit applications, references to c:\windows\system32 are automatically redirected to c:\windows\syswow64. Similar for registry access.

3rd-party drivers manufacturers may also install a test application, e.g. SQL*PLUS for Oracle. If that cannot connect to the server, then the driver should be reinstalled and/or the vendor should be engaged.

### ODBC Drivers

For ODBC Drivers, check that the driver exists in the ODBC Administrator.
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
The first connection string explicitly specifies the driver name, the server name, the database name, and whether using integrated security (trusted_connection). This is a DSN-less connection. The second and third connection strings use a DSN, which is an encapsulation of these items that are stored in the registry. User name and password cannot be stored in the DSN and must be specified explicitly.
	
A Data Source Name is a short-cut for applications to load the driver, providing a level of indirection. By using a DSN, you could change the server or database or even database type the application connects to without changing the application.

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

### OLE DB Providers


### .NET Providers


### Installation Support for Various Drivers and Providers
* 3rd-party drivers and Providers are ultimately supported by the vendor.
* For drivers and Providers that come pre-installed with Windows: SQL Server, FoxPro, Microsoft ODBC for Oracle, and Access (and its IISAM drivers, Text, Paradox, dBase, Excel, etc.), generally you must repair or reinstall Windows. The Microsoft Windows support team can assist. These drivers should not be used for new application development.
* For the ACE Provider and the ODBC drivers that derive from it, such as the Excel ODBC driver, the Access or Office teams would support this.
* For the Microsoft DB/2 drivers and Providers, the Host Integration Services team supports this.
* For the Active Directory Provider, the Active Directory team supports this.
* For the Exchange Provider, the Exchange team supports this.
* For the installable Microsoft SQL Server drivers and Providers, the SQL Networking team supports them.
* For 3rd-party SQL Server drivers and Providers, the vendor supports them.

For sample connection strings for testing, visit www.connectionstrings.com. Note: This is a non-Microsoft site.

