# 0800 Driver Install Checking

Note: Driver installation issues are generally the responsibility of the vendor. However, there are some things that you can check on Windows.

Drivers are physically represented on the hard drive as DLLs. Applications need to know how to find the appropriate DLL and load it into the process space. Both ODBC and OLE DB use the registry to locate the Driver or Provider to load into memory.

In the case of ODBC, it is loaded via the ODBC Driver Manager. This is a shim DLL that provides two functions:  
* Loading the Driver DLL into memory via the LoadLibrary Win32 API.
* Providing a generic tracing facility. Once the driver has loaded into memory, the ODBC Driver Manager proxies the calls between the application and the driver. This proxy functionality is what allows for the tracing functionality. For performance and other reasons, this trace is not recommended.

In the case of OLE DB, it is loaded via COM APIs, such as CoCreateInstance (C++) or CreateObject (VBA/VBScript).

For .NET Providers, the DLLs are loaded from the Global Assembly Cache (typical), or from the application directory, according to .NET search rules. The registry is not used.

There are also .NET Providers for ODBC Drivers and OLE DB Providers, and once the .NET Provider DLLs are loaded, they follow the ODBC or OLE DB rules for loading the actual driver or Provider DLLs.

PROCMON, from www.sysinternals.com, can be used to trace the install or load and may indicate if any DLL or registry keys are missing or have permissions issues.

3rd-party drivers manufacturers may also install a test application, e.g. SQL*PLUS for Oracle. If that cannot connect to the server, then the driver should be reinstalled and/or the vendor should be engaged.

### ODBC Drivers

For ODBC Drivers, check that the driver exists in the ODBC Administrator.
```
Start | Run | ODBCAD32.EXE                              or C:\WINDOWS\SYSTEM32\ODBCAD32.EXE
Start | Run | C:\WINDOWS\SYSWOW64\ODBCAD32.EXE          32-bit driver test on 64-bit Windows
```


### OLE DB Providers


### .NET Providers