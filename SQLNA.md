# SQL Network Analyzer (SQLNA)

This is a command-line tool that will read a network packet capture file or a series of chained files and produce a report highlighting potential areas of interest.

### Usage

     `SQLNA captureFile [/output outputFile] [[/sql ipaddress,port]...] /listConv /filterFmt NETMON | WireShark`

Examples:

     `SQLNA c:\temp\mytrace.cap`         ... writes to c:\temp\mytrace.log
     `SQLNA c:\temp\mytrace.pcap`        ... writes to c:\temp\mytrace.log
     `SQLNA c:\temp\mytrace.pcapng`      ... writes to c:\temp\mytrace.log

     `SQLNA c:\temp\mytrace*.cap /output c:\temp\trace.log`

     `SQLNA c:\temp\mytrace.cap /sql 10.0.0.2,1433`     ... hints at SQL Server

Supported file formats:  NETMON 2.x, PCAP, PCAPNG, ETL.  (ETL files must end with .ETL)
Supported link types:    Ethernet

### Installation

This is a C# application and requires the full .NET 4.x framework on Windows.
Download the SQLNA.EXE executable to a folder of your choice. It is ready to use.

### Graphical Command Builder

[[SQL Server Network Analyzer UI|SQLNAUI]] provides a graphical interface to select files for parsing and setting options. Download SQLNAUI.EXE into the same folder as SQLNA.EXE. It is ready to use and will build the command-line and execute SQLNA.EXE from the GUI interface.


### Reports

* Listing all files read including the beginning and ending timestamps found in each file to help line up with other logs.
* Listing the amount of SQL Server traffic found compared to overall TCP traffic.
* Listing all SQL Servers found, regardless of port number, along with statistics about each server.
* Optional, off by default: Listing statistics about all successful connections.
* Listing all SQL conversations that end with a reset connection, along with statistics.
* Listing all SQL conversations that do not complete a login, or where the LoginAck comes after the connection was closed.
* Listing all SQL conversations that had an Attention packet.
* Listing all SQL conversations that did not use TLS 1.2 and whether requested by the client or forced by the server.
* Listing ephemeral port usage.
* Listing SQL Browser traffic.
* Listing failed Kerberos SPN requests.
* Listing failed DNS requests.
* A CSV file with statistics on each TCP and UDP conversation that you can filter and pivot in Excel.
* A diagnostic file containing the console window output plus additional information.

## Reports In-Depth

### Report Header

![Report Header](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_HEADER.jpg)

### Traffic Report

![Traffic Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_TRAFFIC.jpg)

### Files Report

![Files Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_FILES.jpg)

### SQL Servers Report

![SQL Servers Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_SQL_SERVERS.jpg)

### Successful Conversations Report (Off by default)

![Successful Conversations Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_SUCCESFUL.jpg)

### Reset Conversations Report

![Reset Conversations Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_RESETS.jpg)

![Clustered Resets Example Histogram](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_RESETS_HISTOGRAM.jpg)

### Login Failures and Connection Timeouts Report

![Login Failures Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_LOGIN_FAILURE.jpg)

![Login Progress Flags](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_LOGIN_PROGRESS_FLAGS.jpg)

### Attention Report

![Attention Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_ATTENTION.jpg)

### TLS Report

![TLS Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_TLS.jpg)

### Ephemeral Ports Report

![Ephemeral Ports Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_EPHEMERAL_PORTS.jpg)

### SSRP Report

![SSRP Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_SSRP.jpg)

### Kerberos Report

![Kerberos Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_KERBEROS.jpg)

### DNS Report

![DNS Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_DNS.jpg)





