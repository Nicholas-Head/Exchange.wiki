## Introduction
This technical documentation provides step-by-step instructions on how to migrate an existing Distribution List to an Office 365 Group in Exchange Online using PowerShell. The script exports the members of the Distribution List to a CSV file, removes the original Distribution List, creates a new Office 365 Group, and adds the members to it. Finally, it enables the "Send copies of group conversations and events to group members" feature for the new group.

## Prerequisites
Before running this PowerShell script, the following prerequisites must be met:

* You must have the Exchange Online PowerShell module installed.
* You must be an Exchange Online administrator to run the script.

## Code
https://github.com/Nicholas-Head/Exchange/blob/main/MigrateDistToM365Groups

# Code Overview



## The PowerShell script is divided into five parts:

Connecting to Exchange Online
Exporting the members of the Distribution List to a CSV file
Removing the original Distribution List
Creating a new Office 365 Group and adding the members
Enabling the "Send copies of group conversations and events to group members" feature for the new group

## Connecting to Exchange Online
The first part of the code establishes a connection to Exchange Online using the Connect-ExchangeOnline cmdlet. The cmdlet takes a user principal name (UPN) as an argument to authenticate the user with Exchange Online. In this code, yourUPN is a placeholder for the actual UPN that will be used to authenticate. The ShowProgress parameter is set to $true to display a progress bar.

## Exporting the members of the Distribution List to a CSV file
The second part of the code exports the members of the Distribution List to a CSV file using the Get-DistributionGroupMember cmdlet. The members' names and primary SMTP addresses are selected using the Select-Object cmdlet and stored in the $members variable. The Export-Csv cmdlet is used to export the members to a CSV file located at "C:\DistListMembers.csv" without including the type information.

## Removing the original Distribution List
The third part of the code removes the original Distribution List using the Remove-DistributionGroup cmdlet. The -Identity parameter specifies the name of the Distribution List to be removed, which is stored in the $distListName variable. The -Confirm:$false parameter is used to suppress the confirmation prompt, and the -Verbose parameter is used to display a detailed output of the command.

## Creating a new Office 365 Group and adding the members
The fourth part of the code creates a new Office 365 Group and adds the members to it using the New-UnifiedGroup cmdlet. The -DisplayName parameter specifies the display name of the new group, which is the same as the original Distribution List. The -Alias parameter specifies the email alias of the new group, which is also the same as the original Distribution List. The -PrimarySmtpAddress parameter specifies the primary SMTP address of the new group, which is formed by adding "@yourdomain.com" to the display name of the group. The -Owners parameter specifies the owner of the new group, which is set to [ExchangeSA@contoso.com](mailto:ExchangeSA@contoso.com). The -Members parameter specifies the members of the new group, which are the primary SMTP addresses stored in the $members variable. The -RequireSenderAuthenticationEnabled parameter is set to $false to allow anyone to send email to the group, and the -Verbose parameter is used to display a detailed output of the command.

## Enabling the "Send copies of group conversations and events to group members" feature for the new group
The fifth part of the code enables the "Send copies of group conversations and events to group members" feature for the new group using the Set-UnifiedGroup