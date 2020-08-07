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

This report displays the version of SQL Network Analyzer, the command-line used to run the tool, and the date on which the analysis was performed.

![Report Header](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_HEADER.jpg)

### Files Report

This report displays all the files included in the report, including the start and end time of each file, and the file size. In later reports, the Files column shows which file the conversation starts and ends in to make it easier to locate the beginning or end of the conversation for manual analysis.

Note: Files are ordered by the timestamp of the frames in the file, not by filename and not by the file's timestamp. If the last file of a chained NMCAP capture was terminated improperly, the frame table won't be written and it may appear first in the list.

**WARNING** SQL Network Analyzer loads all files into memory to perform the analysis. The size of all files should not exceed RAM * 0.8. If you have a large number of chained files, you can partition them in subfolders and analyze each group separately.

While, SQL Network Analyzer can read files larger than 2GB, but many analysis tools cannot. To prevent problems and to improve filter performance when performing a manual analysis, generate chained captures of between 100MB and 200MB.

![Files Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_FILES.jpg)

### Traffic Report

This report shows the total amount of TCP traffic in the trace and the total amount of SQL traffic in the trace. If the amount of SQL traffic is a low % of the overall traffic and there are connection reliability issues, it could be an indication of a large amount of other traffic, such as a backup, flooding the network and reducing reliability.

![Traffic Report](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/SQLNA/REPORT_TRAFFIC.jpg)

### SQL Servers Report

This report shows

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





