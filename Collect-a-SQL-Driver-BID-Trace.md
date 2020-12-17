# Collect a SQL Server Driver Built-In Diagnostic (BID) Trace

### What is a BID Trace

The built-in diagnostic trace outputs the state of various driver APIs. This is a very detailed trace that can reveal information about issues that the driver may encounter. The trace records the process and thread ID to keep various activities separate, as well as a timestamp accurate to the system timer resolution (about 100ns).

### BID Trace vs ODBC Trace

An ODBC trace is performed by the ODBC Driver Manager, a shim DLL between the application and the driver. This DLL acts as a proxy, and as such, intercepts all driver calls and can log the ODBC API state of any ODBC driver.

This trace has a number of major disadvantages over BID traces:
1. It is very slow and can significantly impact application performance.
1. It is very difficult to configure to trace server applications.
1. It only traces the high-level API between the application and the driver and shows no internal driver state.

### What Can Be Traced using BID Tracing

* Almost all Windows-based data access components, including ADO, JDBC XA Transactions, and managed providers.
* SQL Servers up through SQL 2014. SQL 2016 and later can be traced via XEvent SNI tracing.
* SQL Server ODBC Drivers for Linux (special instructions apply).

### What Cannot Be Traced using BID Tracing

* The Microsoft JDBC Driver. See https://docs.microsoft.com/en-us/sql/connect/jdbc/tracing-driver-operation?view=sql-server-ver15
* .NET Core System.Data and Microsoft.Data libraries.
* Non-Microsoft drivers and Providers. These often have their own trace functionality.

### When to Use BID Tracing

BID tracing is generally warranted if you need to see specifics of the driver actions. Two main scenarios present themselves:

1. In a network trace, you see an unexpected behavior from the driver or server, such as:  
1.1. A long delay where there should be none, such as a delay in sending out the PreLogin packet after the TCP 3-way handshake. The BID trace may reveal an internal API taking a long time, such as a call to Active Directory or the DNS server.  
1.2. Unexpectedly closing the connection, e.g. after the TCP 3-way handshake, or in the middle of SSL handshake. It can also reveal how much of the Connection Timeout was spent on preparing to put the first packet on the wire.

In the above cases, the client and server network trace should agree on the bad behavior. Take the BID trace of the server if it is the entity with the delay or closing the connection. Likewise, take it of the client driver if the delay or closure originates on the client.

2. The client is making a local connection to the server and that is failing and you cannot reproduce it in a remote connection in order to take a network trace.

In this case, trace both the client and server.

### References

* https://bobsql.com/using-sql-servers-snitrace-to-troubleshoot-networking-issues-2/
* Older (manual) instructions: https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2008/cc765421(v=sql.100)