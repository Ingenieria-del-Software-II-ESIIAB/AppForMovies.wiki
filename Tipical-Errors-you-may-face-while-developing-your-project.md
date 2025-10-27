# A network-related or instance-specific error occurred while establishing a connection to SQL Server
When connecting to a SQL Server instance, you may encounter one or more [error messages](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/network-related-or-instance-specific-error-occurred-while-establishing-connection#common-sql-server-connection-error-messages). This [article](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/network-related-or-instance-specific-error-occurred-while-establishing-connection) explains how to collect the necessary information to diagnose these issues and outlines a structured troubleshooting approach to help you resolve these issues, starting with basic checks and moving on to more advanced techniques.

## Error while attempting to run SqlServer

This error can happen while running Visual Studio 2022 on Windows 11, because the size of the physical sector of the Hard Disk is not supported by SqlServer. 
First, check the size of the physical sector of your Hard Disk in the command line (cmd):
```
fsutil fsinfo sectorinfo c:
```
If it is higher than 4095, follow the next steps to solve it:
1. Run the **Registry Editor** as Administrator.
1. Navigate to: Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\stornvme\Parameters\Device
1. Select Edit > New > **Multi-String Value (Valor de Cadena Múltiple)**, and name it: **ForcedPhysicalSectorSizeInBytes**
1. Right-click on the name you have created and select **Modify**, then enter: **4095** in the field **Value data (Información del Valor)**.
1. Click OK and close the Registry Editor.
1. Reboot the machine.



## SqlException: Logon failed for login due to trigger execution
###  Error 17892


```
Logon failed for login 'MachineXXX\Usuario' due to trigger execution.
Changed database context to 'master'.
Changed language setting to us_english. (Framework Microsoft SqlClient Data Provider)
```

This error may go away by deleting the old LocalDb instance that is created by default when visualstudio is installed and creating a new one with the same name.So follow these steps.

**1.** Open powershell on your machine (_Visual Studio\Tools\Command Line\Developer PowerShell_) and run the following commands.

`SqlLocalDb info`


It should list all the localdb instance names in your machine. The result should show just one result: MSSQLLocalDB

**2.** Delete your existing instance that is not working which will allow for a new instance by the same name to be created. Don't worry it will not delete your database files.

 `SqlLocalDb delete "MSSQLLocalDB"`

The result should show :LocalDB instance "MSSQLLocalDB" deleted. In case your instance is already running try stopping it before trying the delete command using the statement: 

`SqlLocalDb stop "MSSQLLocalDB"`

**3.** Create a new instance of LocalDB:

`SqlLocalDb create "MSSQLLocalDB"`

it should create a new fresh instance with the default name. The result should show something like:
LocalDB instance "MSSQLLocalDB" created with version 15.0.4153.1. The version will depend on the SqlServer you have installed on your machine.

**4.** Check your database:

`SqlLocalDb info "MSSQLLocalDB"`

Checks to see the status of your newly created instance. Don't bother that the instance will be shown as stopped, this is normal. It will start upon connection. The result should show:

```
Name:               MSSQLLocalDB
Version:            15.0.4153.1
Shared name:
Owner:              MACHINE_NAME\username
Auto-create:        Yes
State:              Stopped
Last start time:    29/06/2022 3:16:59 pm
Instance pipe name:
```
