## Introduction
This PowerShell code is designed to create a distribution list in Exchange Online and add users to it. It uses the Exchange Online PowerShell module to connect to Exchange Online and perform the necessary tasks.

## Code
https://github.com/Nicholas-Head/Exchange/blob/main/CreateDistList
`#First, connect to Exchange Online`
`Connect-ExchangeOnline -UserPrincipalName yourUPN -ShowProgress $true`

`# Next, create a new distribution list`
`New-DistributionGroup -Name "MyDistributionList" -Alias "MyDistributionList" -PrimarySmtpAddress "MyDistributionList@yourdomain.com" -ManagedBy "user1@yourdomain.com"`

`# Add users to the distribution list`
`Add-DistributionGroupMember -Identity "MyDistributionList" -Member "user2@yourdomain.com","user3@yourdomain.com"`


## Code Overview
The code is broken down into three main parts:

## Connecting to Exchange Online
Creating a new distribution list
Adding users to the distribution list
Connecting to Exchange Online
The first part of the code connects to Exchange Online using the Connect-ExchangeOnline cmdlet. This cmdlet takes a user principal name (UPN) as an argument to authenticate the user with Exchange Online. In this code, yourUPN is a placeholder for the actual UPN that will be used to authenticate.

Once the user is authenticated, the code will establish a connection to Exchange Online and display a progress bar with the ShowProgress parameter set to $true.

## Creating a new distribution list
The second part of the code creates a new distribution list using the New-DistributionGroup cmdlet. This cmdlet takes several parameters to configure the distribution list, including the name, alias, primary SMTP address, and managed by user. In this code, the distribution list will be named MyDistributionList, with an alias of MyDistributionList, a primary SMTP address of MyDistributionList@yourdomain.com, and it will be managed by user1@yourdomain.com.

## Adding users to the distribution list
The final part of the code adds users to the distribution list using the Add-DistributionGroupMember cmdlet. This cmdlet takes two parameters: the identity of the distribution list (in this case, MyDistributionList), and the members to be added to the list (in this case, user2@yourdomain.com and user3@yourdomain.com).

## Conclusion
In summary, this PowerShell code connects to Exchange Online, creates a new distribution list, and adds users to it. It is a simple and straightforward way to manage distribution lists in Exchange Online using PowerShell.