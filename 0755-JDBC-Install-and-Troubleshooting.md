
# JDBC
This is a reference guide to JDBC, where to find the driver and supporting documentation as well as how to install on various OS's with troubleshooting SQL connections. 

### DISCLAIMER

Microsoft CSS will not troubleshoot JDBC connections where there is a 3rd party connection pool manager in place. Troubleshooting with a 3rd party connection pool manager has the potential to expose Intellectual Property information.

[JDBC Driver Download](https://learn.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server?view=sql-server-ver16)

[Connection String Properties](https://learn.microsoft.com/en-us/sql/connect/jdbc/setting-the-connection-properties?view=sql-server-ver16)

### JDBC Driver Version Changes 

[10.2](https://techcommunity.microsoft.com/t5/sql-server-blog/jdbc-driver-10-2-for-sql-server-released/ba-p/3100754)
[11.2](https://techcommunity.microsoft.com/t5/sql-server-blog/jdbc-driver-11-2-for-sql-server-released/ba-p/3595479#:~:text=There%20is%20one%20breaking%20change%20in%20the%2011.2,return%20a%20string%20instead%20of%20just%20a%20Boolean)
[12.2](https://techcommunity.microsoft.com/t5/sql-server-blog/jdbc-driver-12-2-for-sql-server-released/ba-p/3731398)
[12.4](https://techcommunity.microsoft.com/t5/sql-server-blog/jdbc-driver-12-4-for-sql-server-released/ba-p/38899)

### JDBC Requirements
[JRE](https://learn.microsoft.com/en-us/sql/connect/jdbc/system-requirements-for-the-jdbc-driver?view=sql-server-ver16) - The JRE version must match the driver with the JRE version specified in the name.  Example mssql-jdbc-9.4.1.jre8.jar requires JRE1.8 and mssql-jdbc-9.4.1.jre11.jar requires JRE11.

[CLASSPATH](https://learn.microsoft.com/en-us/sql/connect/jdbc/using-the-jdbc-driver?view=sql-server-ver16#setting-the-classpath) - Is a Java environment variable that contains the directory path and binary jar files Java will need to execute the desired application.  This is a requirement to specify what driver and dependencies binary jar files Java will need to run. The very minimum CLASSPATH includes current working directory ".;" and the location of the JDBC driver jar file. 

CLASSPATHs can be defined in either the operating system environment variable or contained in the application environment itself, like Tomcat.  If the CLASSPATH is defined in the application environment the application vender or developer will have to be engaged to ensure proper CLASSPATH configurations are in place. 

## JDBC configuration
This document is based off of the latest 12.4 Driver installed in the root of C drive.

#### Set the CLASSPATH

Command Prompt - Set CLASSPATH=.\;C:\sqljdbc_12.4\enu\mssql-jdbc-12.4.0.jre8.jar

GUI - Setting / System / Advanced System / Settings Environment Variable 
Create a new System Variable set Variable Name = CLASSPATH and set Variable Value = ".\;C:\sqljdbc_12.4\enu\mssql-jdbc-12.4.0.jre8.jar" 

_Command prompt setting is a temporary setting and will be removed when you close the command prompt window_
_GUI is a permanent setting and will require a reboot_


### Connection Strings with passed in credentials
#### SQL Authentication
```
String connectionUrl = "jdbc:sqlserver://ServerName:Port;user=mySQLAuthAccount;password=myPassword;trustServerCertificate=true;";
```

#### Windows AD Auth without integrated security
```
String connectionUrl
="jdbc:sqlserver://ServerName:Port;user=myADAuthAccount;password=myPassword;Domain=mydomain;trustServerCertificate=true;javaAuthentication=NTLM";
```

#### Windows AD Authentication with Kerberos and without integrated security
```
String connectionUrl
="jdbc:sqlserver://ServerName:Port;user=myADAuthAccount;password=myPassword;Domain=mydomain;trustServerCertificate=true;javaAuthentication=JavaKerberos";
```

## Integrated NTLM connection

#### Additional requirements
The client machine _MUST_ be on a windows domain.

mssql-jdbc_auth-<version>-<arch>.dll file must be in the [PATH](https://learn.microsoft.com/en-us/sql/connect/jdbc/building-the-connection-url?view=sql-server-ver16#Connectingintegrated).  You can either modify and add the path or copy the file into an already established path.

64Bit DLL
```
Set Path=%Path%;C:\sqljdbc_12.4.1.0_enu\sqljdbc_12.4\enu\auth\x64\mssql-jdbc_auth-12.4.1.x64.dll
```
32Bit DLL
```
 Set Path=%Path%;C:\sqljdbc_12.4.1.0_enu\sqljdbc_12.4\enu\auth\x86\mssql-jdbc_auth-12.4.1.x86.dll
```
Connection String
```
String connectionUrl
="jdbc:sqlserver://ServerName:Port;integratedSecurity=true;Domain=mydomain;trustServerCertificate=true;javaAuthentication=NTLM";
```
## Integrated Kerberos connections

#### Prerequisites

* Must be a part of a domain
* Must have SSSD installed and configured (Linux OS)
* Must have KLIST installed and configured (Linux OS)

mssql-jdbc_auth-<version>-<arch>.dll file must be in the [PATH](https://learn.microsoft.com/en-us/sql/connect/jdbc/building-the-connection-url?view=sql-server-ver16#Connectingintegrated).  You can either modify and add the path or copy the file into an already established path.

64Bit DLL
```
Set Path=%Path%;C:\sqljdbc_12.4.1.0_enu\sqljdbc_12.4\enu\auth\x64\mssql-jdbc_auth-12.4.1.x64.dll
```
32Bit DLL
```
 Set Path=%Path%;C:\sqljdbc_12.4.1.0_enu\sqljdbc_12.4\enu\auth\x86\mssql-jdbc_auth-12.4.1.x86.dll
```
You also have to create a Jaas.conf file. This file does not come with the driver by default and does not get installed with Java. You will also need to tell the environment where to find this file. You can do this by either modifying the Java.Security file or adding the file via parameter when you load your environment or application.

The Jaas.conf files will allow java to use the current context of the logged in user. It will also tell java to use current cached Kerberos tickets.

In the Java.Security file you will need to modify the following line
```
#
# Default login configuration file
#
login.config.url.1=C:=\Path to the File\jaas.conf
```

Alternative via parameter
when using this method you should also use the same parameter when you compile the java file
```
javac -Djava.security.auth.login.config=c:\myDirectory\Jaas.conf myapp.java
java -Djava.security.auth.login.config=c:\myDirectory\Jaas.conf myapp
```

#### Jaas.conf file
```
SQLJDBCDriver { 
com.sun.security.auth.module.Krb5LoginModule required 
useTicketCache=true; 
};
```

Connection String
```
String connectionUrl
="jdbc:sqlserver://ServerName:Port;integratedSecurity=true;Domain=mydomain;trustServerCertificate=true;javaAuthentication=JavaKerberos;";
```

#### Sample Code
All JDBC drivers come with sample code in the "\sqljdbc_12.4\enu\samples\" directory.  The one most commonly used will be in the  "\sqljdbc_12.4\enu\samples\connections\ConnectURR.java".
create a file called ConnectURL.java or use the ConnectURL.java from the sampled suppled with the driver.
```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;


public class ConnectURL {
    public static void main(String[] args) {

        // Create a variable for the connection string. Base the connection string on the previous examples supplied in the above documentation.
        String connectionUrl = "jdbc:sqlserver://ServerName:Port;user=SQLAuthAccount;password=SomePassword;trustServerCertificate=true;";

        try (Connection con = DriverManager.getConnection(connectionUrl); Statement stmt = con.createStatement();) 
	{
                String SQL = "SELECT @@version";
	        ResultSet rs = stmt.executeQuery(SQL);
                // Iterate through the data in the result set and display it.
                while (rs.next()) 
		{
                     System.out.println(rs.getString(1));
            	}
        }
        // Handle any errors that may have occurred.
        catch (SQLException e) 
        {e.printStackTrace();    }
  }
}
```

## [JDBC Driver Tracing](https://learn.microsoft.com/en-us/sql/connect/jdbc/tracing-driver-operation?view=sql-server-ver16)
