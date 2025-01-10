# Wiki
Welcome to the PrintQueue Monitor and Cleaner wiki! Here you will find detailed information about using, configuring, and troubleshooting the script.

## Overview
The PrintQueue Monitor and Cleaner is a PowerShell script that monitors and cleans print queues by identifying print jobs stuck for more than 3 minutes. It includes robust error handling, optional spooler restarts, and detailed logs.

## Installation
## Prerequisites
### PowerShell Version:
- The script requires PowerShell 5.1 or later.
- Check your version by running:
`$PSVersionTable.PSVersion`

### Administrator Privileges:
- The script must be executed with admin rights to manage the print spooler service.
### PrintManagement Module:
- The script uses the Get-PrintJob and Remove-PrintJob cmdlets from the PrintManagement module.
- If these cmdlets are unavailable, install the module using:
`Install-Module -Name PrintManagement -Force`
- Note: Ensure PowerShellGet is updated before installing the module. Update it using:
`Install-Module PowerShellGet -Force`

## # Usage
## Running the Script
1. Manually via PowerShell: Execute the script using:
`PowerShell -ExecutionPolicy Bypass -File "C:\Scripts\ClearStuckPrintJobs.ps1"`
2. Automated Execution:

Use Task Scheduler to automate the script (See "Automation" below).

## Configuration
The script is configurable with the following variables:

<html>
<body>
<!--StartFragment-->
Variable | Description | Default Value
-- | -- | --
$StuckThresholdMinutes | Threshold in minutes to detect stuck print jobs. | 3 minutes
$RetryWaitMinutes | Wait time before rechecking for stuck print jobs. | 1 minute
$LogFile | Path to the log file for successful actions. | C:\Scripts\PrintQueueCleanup.log
$ErrorLogFile | Path to the log file for errors. | C:\Scripts\PrintQueueErrors.log

<!--EndFragment-->
</body>
</html>

# FAQs
### Q: Can this script run on a remote server?
Yes, but the PrintManagement module and required permissions must be configured on the remote machine. Use tools like PowerShell Remoting to run the script remotely.

### Q: Will the logs grow indefinitely?
No, the script overwrites the logs on each execution to prevent excessive growth.