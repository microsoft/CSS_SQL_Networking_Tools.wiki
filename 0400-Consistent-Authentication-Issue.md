# 0400 Consistent Authentication Issue

### 0400.1 Typical Error Messages

* Cannot generate SSPI context
* Login failed for user '(null)'
* Login failed for user ''
* Login failed for user 'NT AUTHORITY\ANONYMOUS LOGON'
* Login failed for user 'JohnDoe'
* Login failed for user 'CONTOSO\JohnDoe'
* Login failed. The login is from an untrusted domain and cannot be used with Windows authentication.
* SQL Server does not exist or access denied   (this can also be a network error)

### 0400.2 Moving Parts

The initial goal is to try to isolate which of the moving parts is causing the problem.

![Moving Parts](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/MovingParts.png)

### 0400.3 Pre-Work

**0400.3.1** Please perform the initial data collection and narrowing steps: [[0100 Initial Data Collection and Scoping Questions]]. This will help get a macro perspective of the scope of an issue, such as whether the issue affects multiple computers or just one, or whether only those computers in a specific data center are facing issues. This can help focus the troubleshooting steps. It will also make you prepared for discussing the issue with Microsoft Support should you choose to do so.

**0400.3.2** Make sure you understand the application architecture. Make a summary in a succinct form, similar to the below description:

* There are two domains involved: CONTOSO and FABRIKAM.
* The client (SPARKY.CONTOSO.COM) is Windows 2012.
* The user (CONTOSO\JOHNDOE) runs EDGE and connects to a web server (_HTTP://WEB01.CONTOSO.COM/Accounting) using Integrated security.
* The IIS app pool runs as (CONTOSO\WEB_SVC).
* The web server connects to SQL Server 2014 (SQLProd01.FABRIKAM.COM\Accounting on port 1433) using the SqlClient .NET 4.6.2 Provider and delegates the user credentials to SQL Server via integrated security.
* The SQL Server service account is FABRIKAM\SQL_SVC_01.

**0400.3.3** Collect the SPN information based on the service accounts identified in the description. e.g.
```
SETSPN -L CONTOSO\WEB_SVC > c:\temp\spns.txt             > creates a new file
SETSPN -L FABRIKAM\SQL_SVC_01 >> c:\temp\spns.txt        >> appends to a file
```

### 0400.4 Directory Services Specific Error Messages
If the SQL Server ERROLOG file contains the following messages and you have confirmed that this is the issue you are dealing with:
```
	Error -2146893039 (0x80090311): No authority could be contacted for authentication.
	Error -2146893052 (0x80090304): The Local Security Authority cannot be contacted.
```
then this is an Active Directory issue. The domain controller cannot be contacted by Windows on the SQL Server machine, or the local security service (LSASS) is having a problem.

If you need assistance, the Microsoft Active Directory team can assist in diagnosing this issue.

### 0400.5 Login Failed Error Codes
If you are troubleshooting a Login Failed error message, the SQL Server ERRORLOG file can give more information in the SQL State value with Error 184456 (Login Failed).

| State | Description |
| ----: | :---------- |
| 1 | Error information is not available. This state usually means you do not have permission to receive the error details. Contact your SQL Server administrator for more information. |
| 2 | User ID is not valid. |
| 5 | User ID is not valid. |
| 6 | An attempt was made to use a Windows login name with SQL Server Authentication. |
| 7 | Login is disabled, and the password is incorrect. |
| 8 | The password is incorrect. |
| 9 | Password must be changed. |
| 11 | Login is valid, but server access failed. One possible cause of this error is when the Windows user has access to SQL Server as a member of the local administrators group, but Windows is not providing administrator credentials. To connect, start the connecting program using the Run as administrator option, and then add the Windows user to SQL Server as a specific login. |
| 12 | Login is valid login, but server access failed. |
| 18 | Password must be changed. |

These errors should be relatively easy to correct.

### 0400.6 Special Login Failed Errors

**0400.6.1 Login Failed for user '' (empty string)**
Empty string means that SQL tried to hand-off the credentials to LSASS but there was some problem. Either LSASS was not available or the domain controller could not be contacted. You may also see the corresponding SSPI error codes logged as noted in section **0400.4** above.:

SSPI handshake failed with error code 0x80090311 while establishing a connection with integrated security; the connection has been closed.  
SSPI handshake failed with error code 0x80090304 while establishing a connection with integrated security; the connection has been closed.

These codes translate as following:

Error -2146893039 (0x80090311): No authority could be contacted for authentication.  
Error -2146893052 (0x80090304): The Local Security Authority cannot be contacted.

You may also see a NETLOGON event posted in the System event log on the SQL machine. e.g.  
> Source: NETLOGON  
> Date: 8/12/2012 8:22:16 PM  
> Event ID: 5719  
> Task Category: None  
> Level: Error  
> Keywords: Classic  
> User: N/A  
> Computer: SQLProd01  
> Description:  
> This computer was not able to set up a secure session with a domain controller in domain NORTHAMERICA due to the following:
> The remote procedure call was cancelled. This may lead to authentication problems. Make sure that this computer is connected to the network. If the problem persists, please contact your domain administrator.

You can take the offending DC off-line or use NLTEST.EXE to switch DCs on the fly.

The query the DC: NLTEST /SC_QUERY:CONTOSO  
To change the DC: NLTEST /SC_RESET:CONTOSO\DC03

If you need assistance, the Microsoft Active Directory team can assist in diagnosing this issue.

**0400.6.2 Login Failed for user '(null)'**
This means that LSASS was not able to decrypt the security token using the SQL Server service account credentials. The main reason for this is that the SPN is associated with the wrong account.

SETSPN -X and -Q are good commands to check for duplicate or misplaced SPNs.

You can also download the [Kerberos Configuration Manager](https://techcommunity.microsoft.com/t5/sql-server/released-microsoft-kerberos-configuration-manager-for-sql-server/ba-p/385744).  
Also: <https://support.microsoft.com/en-us/help/2985455/kerberos-configuration-manager-for-sql-server-is-available>

**0400.6.3 Login failed for user 'NT AUTHORITY\ANONYMOUS LOGIN'**
There are at least three scenarios for this issue:
1. The application using NTLM credentials and trying to do a double-hop. For double-hop, if on the same machine, you can set the DisableLoopback or BackConnectionHostNames registry values. If you intend on using Kerberos, then the SPN may be specifying the wrong server name, DNS-suffix, or port number, or you may have to create an SPN. The service account may not be trusted for delegation. The user account may be marked as Sensitive in Active Directory. There are many more reasons why Kerberos may not function as intended.
1. If no double-hop is involved, then it could also mean that there are Duplicate or misplaced SPNs and the client is running as LocalSystem or other machine account that gets NTLM credentials instead of Kerberos credentials.
1. The Local Security Policy | Security Options | Network Security can be configured not to use the machine account for local accounts going off-box; it would use Anonymous credentials instead.


