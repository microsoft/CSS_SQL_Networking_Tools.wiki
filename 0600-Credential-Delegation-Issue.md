# 0600 Credential Delegation (double Hop) Issue

### 0600.1 Is this the correct workflow?
Does the issue only affect database connections, or does it affect web and file share connections, too?

**0600.1.1 Typical Error Messages**  
* Cannot generate SSPI Context
* Login failed for user '(null)'
* Login failed for user 'NT AUTHORITY\ANONYMOUS LOGON'

**0600.1.1 Is there a better workflow?**  
* If the issue is intermittent and not consistent, use [[0300 Intermittent or Periodic Network Issue, including connection timeouts|0300 Intermittent or Periodic Network Issue]].
* Does the issue happen with a simple client-server connection? If yes, use [[0400 Consistent Authentication Issue]].
* Is the error a connection timeout or other network failure? If yes, use one of the networking workflows.

### 0600.2 Moving Parts
The initial goal is to try to isolate whether the web server or the SQL Server is not accepting Kerberos credentials. If there are problems after that, we have additional troubleshooting steps.

Here is the conceptual diagram of Kerberos delegation.

![Kerberos Diagram](https://github.com/microsoft/CSS_SQL_Networking_Tools/blob/main/Documentation/Images/Wiki_Workflows/Kerberos%20Diagram.jpg)

### 0600.3 Pre-Work

**0600.3.1 Please perform the initial data collection and narrowing steps:**  
[[0100 Initial Data Collection and Scoping Questions]].  
This will help get a macro perspective of the scope of an issue, such as whether the issue affects multiple computers or just one, or whether only those computers in a specific data center are facing issues. This can help focus the troubleshooting steps. It will also make you prepared for discussing the issue with Microsoft Support should you choose to do so.

**0600.3.2 Make sure you understand the application architecture. Make a summary in a succinct form, similar to the below description:**

* There are two domains involved: CONTOSO and FABRIKAM.
* The client (SPARKY.CONTOSO.COM) is Windows 2012.
* The user (CONTOSO\JOHNDOE) runs EDGE and connects to a web server (`HTTP://WEB01.CONTOSO.COM/Accounting`) using Integrated security.
* The IIS app pool runs as (CONTOSO\WEB_SVC).
* The web server connects to SQL Server 2014 (SQLProd01.FABRIKAM.COM\Accounting on port 1433) using the SqlClient .NET 4.6.2 Provider and delegates the user credentials to SQL Server via integrated security.
* The SQL Server service account is FABRIKAM\SQL_SVC_01.

**0600.3.3 Collect the SPN information based on the service accounts identified in the description. e.g.**
```
SETSPN -L CONTOSO\WEB_SVC > c:\temp\spns.txt             > creates a new file
SETSPN -L FABRIKAM\SQL_SVC_01 >> c:\temp\spns.txt        >> appends to a file
```

**0600.3.4 View ASPX/ASMX Web Site Credentials**  
A number of sections below will have reference to the DIAGINFO.ASPX page, which can be placed in most ASP.NET .ASPX-page-based web sites, and may also work with .ASMX web services. But it will probably not work with MVC web sites. Read the topic linked below and see if you can place it in your web site. It does not require any DLLs and is just an in-line scripted page. Restarting IIS is required.

[[Determine If I have Delegatable Credentials in my ASPX Web Site]]


### 0600.4 Alternate Delegation Scenarios to be Aware of

**0600.4.1 IIS and SQL Server on the same machine**  
As long as DIAGINFO.ASPX (see 0600.3.4 above) shows either NTLM or Kerberos credentials with an Impersonation Level of either Impersonation or Delegatable, this scenario should work. If not, make sure the user can connect directly to the SQL Server machine. If not, troubleshoot as a regular Authentication issue. If the user can connect to the SQL Server, then you may be running into an issue that can be resolved by the DisableLoopbackChecks or BackConnectionHostNames registry keys. See https://support.microsoft.com/en-us/help/926642/error-message-when-you-try-to-access-a-server-locally-by-using-its-fqd

**0600.4.2 Constrained Delegation**  
Normal Kerberos delegation is "unconstrained" or "full" since you can delegate credentials to any machine or service that has the appropriate SPNs defined and the service account is Trusted for Delegation. You can also set up Constrained delegation, where credentials can only be delegated to named back-end servers. Constrained delegation can force Kerberos authentication, or when connecting to a back end resource, such as a file share, where Kerberos cannot be used, can be configured to use "Any" authentication.

**0600.4.3 Multiple Domains**  
If the web server, SQL Server, or user machine/account are not all in the same domain, first validate delegation on systems that are all in the same domain. e.g. if the user and IIS are in Domain A and SQL Server is in domain B, can the web site delegate credentials to a SQL Server in Domain A? Can a user and IIS machine in Domain B delegate to the SQL Server in Domain B?

If same-domain delegation works but cross-domain delegation fails, then the issue is likely domain trusts or selective authentication or similar.

**0600.4.4 IIS Account Impersonation Deconstructed**  
Which IIS account is being used can be somewhat confusing. Fortunately, if using DIAGINFO.ASPX, the "Running as User" and "Name" user accounts give this information. These values should be the same. If not, you should check the web site authentication mode and the web.config impersonation mode.

The topics below show how the different web site settings affect which account will be used.

**0600.4.4.1 ASP.NET Impersonation**  
This is governed by the `<identity impersonate=.../>` tag in the web.config file.  
If FALSE, then the w3wp.exe service account (App Pool account) is used. NTLM or Kerberos can work, but cannot delegate user credentials.  
If TRUE and userName and password attributes are present in the tag, then the account named by userName is used. NTLM or Kerberos can work.  
If TRUE and a userName and password are not supplied, then we are in a true delegation scenario and continue with this workflow.

**0600.4.4.2 Anonymous Authentication / Forms Authentication**  
If TRUE, then the IIS Anonymous account (IUSR) is used. This is a local account and cannot reach off-box resources.  
If FALSE, then continue to the next section.

**0600.4.4.3 Basic Authentication / Digest Authentication**  
The user is logged in locally, no delegation, no double-hop. You can connect using either NTLM or Kerberos to SQL Server.

**0600.4.4.4 Windows Authentication**  
The client's user account will be delegated. Continue with this workflow.

**0600.4.4.4 Claims Authentication**
Claims authentication can use Forms or Windows credentials to get a cookie to the web site, which basically uses Anonymous authentication. This is rare in IIS but more common in SharePoint 2010 and later. In order to delegate credentials, the application must call the Claims to Windows Token Service (C2WTS) in order to get a Windows token (credentials) with which to call and external server. This is necessary when connecting to SQL Server, which does not support Claims Authentication connections. The Name in DIAGINFO.ASPX may look like `+w|username|0` in a Claims-enabled web site. You should engage SharePoint or an appropriate resource to assist with this case.

With a Claims-Enabled web site, the web application could also use a SQL login using the TCP/IP protocol, or explicitly impersonate a Windows account, e.g. Reporting Services Data Source using Stored Credentials, or use the ASP.NET Impersonation settings to impersonate a Windows account or the App Pool account, all of which do not involve delegating the user credentials.



