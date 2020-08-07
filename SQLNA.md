# SQL Network Analyzer (SQLNA)

USAGE:

'     SQLNA captureFile [/output outputFile] [[/sql ipaddress,port]...] /listConv /filterFmt NETMON | WireShark`

`EXAMPLES:`

     `SQLNA c:\temp\mytrace.cap         ... writes to c:\temp\mytrace.log`
     `SQLNA c:\temp\mytrace.pcap        ... writes to c:\temp\mytrace.log`
     `SQLNA c:\temp\mytrace.pcapng      ... writes to c:\temp\mytrace.log`

     `SQLNA c:\temp\mytrace*.cap /output c:\temp\trace.log`

     `SQLNA c:\temp\mytrace.cap /sql 10.0.0.2,1433     ... hints at SQL Server`

`Supported file formats:  NETMON 2.x, PCAP, PCAPNG, ETL.  (ETL files must end with .ETL)`
`Supported link types:    Ethernet`