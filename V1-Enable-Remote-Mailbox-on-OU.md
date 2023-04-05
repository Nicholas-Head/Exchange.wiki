This PowerShell script is designed to check if users in a specific OU have a remote mailbox in Exchange and enable it if not. The script uses the Active Directory PowerShell module to retrieve user objects and the Exchange Online PowerShell module to enable remote mailboxes.

## Requirements
This script requires the following:

* PowerShell 5.1 or later
* Active Directory PowerShell module
* Exchange Online PowerShell module
* Usage

To use this script, perform the following steps:

* Open Windows PowerShell as an administrator.
* Import the Active Directory PowerShell module by running the following command: Import-Module ActiveDirectory
* Import the Exchange Online PowerShell module by running the following command: Import-Module ExchangeOnlineManagement

Connect to both Active Directory and Exchange Online using appropriate credentials by running the following commands:

`Connect-ADObject -Server <ADServerName> -Credential <ADCredential>`
`Connect-ExchangeOnline -Credential <ExchangeCredential>`
`Replace <ADServerName>, <ADCredential> and <ExchangeCredential> with your own values.`

Run the script by running the following command: .\Enable-RemoteMailbox.ps1 -OU <OUName> -LogFile <LogFilePath>
Replace <OUName> with the name of the OU where you want to check and enable remote mailboxes for users.
Replace <LogFilePath> with the path and name of the log file where you want to write the output.

## Script Overview
The script performs the following tasks:

* Connects to Active Directory and Exchange Online using appropriate credentials.
* Retrieves user objects from the specified OU in Active Directory.
* For each user, checks if they have a remote mailbox in Exchange.
* If a user does not have a remote mailbox, enables it in Exchange Online.
* Writes the output to a log file.

## Script Details

The script is broken down into the following sections:

**Connecting to Active Directory and Exchange Online**
The script begins by connecting to both Active Directory and Exchange Online using appropriate credentials. This is done by running the following commands:


`Connect-ADObject -Server <ADServerName> -Credential <ADCredential>`
`Connect-ExchangeOnline -Credential <ExchangeCredential>`
`Replace <ADServerName>, <ADCredential> and <ExchangeCredential> with your own values.`

**Retrieving User Objects**
The script retrieves user objects from the specified OU in Active Directory using the Get-ADUser cmdlet. This is done by running the following command:


`$users = Get-ADUser -Filter * -SearchBase $OU -Properties RemoteRecipientType`
`Replace $OU with the name of the OU where you want to check and enable remote mailboxes for users.`

**Checking and Enabling Remote Mailboxes**
For each user, the script checks if they have a remote mailbox in Exchange using the RemoteRecipientType property. If the user does not have a remote mailbox, the script enables it in Exchange Online using the Enable-RemoteMailbox cmdlet.


`if ($user.RemoteRecipientType -notmatch "RemoteUserMailbox") {`
    `Enable-RemoteMailbox -Identity $user.SamAccountName -RemoteRoutingAddress $user.UserPrincipalName`
    `Write-Log "Enabled remote mailbox for $($user.UserPrincipalName)"`
`}`

**Writing Output to a Log File**
The script writes the output to a log file using the Write-Log function. This function writes the output to both the console and the log file specified