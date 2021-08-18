# SQL Driver Security API Trace (SSPICLIENT)

This is a C++ MFC GUI tool that can perform a number of functions related to driver security negotiations with the server:

1. Trace the SSPI APIs while making a connection to the SQL Server.
2. Check certificates.
3. Flush the Kerberos ticket cache for the current user.

The application GUI consists of of a single form:


### Installation

Download version [2021.08.13.0]() and unzip the executable into a folder, such as c:\temp. No other installation is required.  

Launch by double-clicking on SSPIClient.exe in Windows Explorer. The log file (SSPIClient.log) will be written into the same folder where the executable is located. If run several times, the log will be appended to the existing file.

The application is written in C++ and should run on Windows 7 and newer operating systems. It is an x86 application, so the 32-bit version of the driver must be present as well as the 64-bit driver.