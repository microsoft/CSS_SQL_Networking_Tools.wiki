# Database Connection Test (DBTEST)

The Database Connection Test (DBTEST) tool is designed to show connection timings and command execution timings, as well as being able to perform a connection reliability test.

### Usage
```
     DBTEST [-type SqlClient|ODBC|OLEDB] -connect "connectionstring"
            [-command "command"] [-timeout seconds] [-cursor Firehose|DataSet|None] [-top rows-to-display]
            [-repeat n] [-delay seconds] [-stopOnError]

     Default type    = SqlClient
     Default timeout = 30 seconds (0 = infinite CommandTimeout)
     Default cursor  = Firehose
     Default top     = 10 (display all rows = -1) - applies to DataSet cursor only
     Default repeat  =  1
     Default delay   =  1

     -stopOnError terminates repeated commands after the first error

EXAMPLES:

     DBTEST -connect "server=SQLProd01;database=NorthWind;integrated security=sspi" -command "select * from customers"
     DBTEST -type ODBC -connect "DSN=Accounting;trusted_connection=yes" -command "select * from customers" -cursor dataset -top 20
     DBTEST -type OLEDB -connect "Provider=SQLNCLI11;Data Source=SQLProd01;Initial Catalog=NorthWind;Integrated Security=SSPI" -repeat 100 -stoponerror

Pipe Results to a File:

     DBTEST -connect "server=SQLProd01;database=NorthWind;integrated security=sspi" -command "select * from customers" > c:\temp\dbtest.log
```

### Installation

Download xxxx and unzip into a folder. It is ready to run from the command-line.
