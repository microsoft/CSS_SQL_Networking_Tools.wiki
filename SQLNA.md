# SQL Network Analyzer (SQLNA)

This is a command-line tool that will read a network packet capture file or a series of chained files and produce a report highlighting potential areas of interest. This includes the following features:

* Listing all files read including the beginning and ending timestamps found in each file to help line up with other logs.
* Listing the amount of SQL Server traffic found compared to overall TCP traffic.
* Listing all SQL Servers found, regardless of port number, along with statistics about each server.
* Optional, off by default: Listing statistics about all successful connections.
* Listing all SQL conversations that end with a reset connection, along with statistics.
* Listing all SQL conversations that do not complete a login, or where the LoginAck comes after the connection was closed.
* Listing all SQL conversations that had an Attention packet.
* Listing all SQL conversations that did not use TLS 1.2 and whether requested by the client or forced by the server.
* A report of ephemeral port usage.
* A report on SQL Browser traffic.
* A report on failed Kerberos SPN requests.
* A report on failed DNS requests.
* A CSV file with statistics on each TCP and UDP conversation that you can filter and pivot in Excel.

USAGE:

     `SQLNA captureFile [/output outputFile] [[/sql ipaddress,port]...] /listConv /filterFmt NETMON | WireShark`

EXAMPLES:

     `SQLNA c:\temp\mytrace.cap`         ... writes to c:\temp\mytrace.log
     `SQLNA c:\temp\mytrace.pcap`        ... writes to c:\temp\mytrace.log
     `SQLNA c:\temp\mytrace.pcapng`      ... writes to c:\temp\mytrace.log

     `SQLNA c:\temp\mytrace*.cap /output c:\temp\trace.log`

     `SQLNA c:\temp\mytrace.cap /sql 10.0.0.2,1433`     ... hints at SQL Server

Supported file formats:  NETMON 2.x, PCAP, PCAPNG, ETL.  (ETL files must end with .ETL)
Supported link types:    Ethernet