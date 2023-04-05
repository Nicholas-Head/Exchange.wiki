## Introduction
This PowerShell code is designed to migrate distribution lists from Exchange on-premises to Exchange Online. It uses PowerShell cmdlets to export distribution lists from Exchange on-premises to a CSV file, move them to a specified OU, and then import them to Exchange Online as distribution lists and contacts.

## Code
https://github.com/Nicholas-Head/Exchange/blob/main/MoveLists

## Code Overview
The code is broken down into four main parts:

Connecting to Exchange on-premises
Exporting distribution lists to a CSV file
Moving distribution lists to a specified OU
Importing distribution lists and creating contacts in Exchange Online

## Connecting to Exchange on-premises
The first part of the code prompts for the credentials of an account that has permissions to access the Exchange on-premises environment. It then creates a remote PowerShell session to the Exchange on-premises environment using the New-PSSession cmdlet.

## Exporting distribution lists to a CSV file
The second part of the code exports the distribution lists from Exchange on-premises to a CSV file using the Get-DistributionGroup cmdlet and the Export-Csv cmdlet. The resulting CSV file will contain a list of distribution lists and their properties.

## Moving distribution lists to a specified OU
The third part of the code moves the distribution lists to a specified OU using the Move-ADObject cmdlet. The CSV file exported in the previous step is imported using the Import-Csv cmdlet and then piped to the ForEach-Object cmdlet to iterate over each distribution list and move it to the specified OU.

## Importing distribution lists and creating contacts in Exchange Online
The final part of the code connects to Exchange Online using the Connect-ExchangeOnline cmdlet. It then imports the CSV file containing the distribution lists and their properties using the Import-Csv cmdlet and the ForEach-Object cmdlet to iterate over each distribution list and create it in Exchange Online using the New-DistributionGroup cmdlet. The code also creates a contact for each distribution list using the New-MailContact cmdlet.

## Conclusion
In summary, this PowerShell code migrates distribution lists from Exchange on-premises to Exchange Online using PowerShell cmdlets to export the distribution lists, move them to a specified OU, and import them to Exchange Online as distribution lists and contacts. This is a powerful tool for managing distribution lists in Exchange Online and streamlining the migration process.