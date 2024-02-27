# Install Az PowerShell module

## Windows

Open PowerShell with admin privileges & install PowerShellGet module.

`Install-Module -Name PowerShellGet -Force`

Set execution policy to remote signed.

`Get-ExecutionPolicy -List`

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

Install the Az PowerShell module

`Install-Module -Name Az -Repository PSGallery -Force`

## MacOS/ Linux

Install PowerShell version 7 or higher.

Open a terminal and type `pwsh` to start PowerShell.

Install the Az PowerShell module.

`Install-Module -Name Az -Repository PSGallery -Force`

# Connect to Azure

Open a PowerShell terminal.

Connect to your Azure account.

`Connect-AzAccount`

Type in your credentials to the window that opens to log in.

In Newcastle University RSE team we have one Tenant Id and each project is a Subscription within that Tenancy.

Get a list of subscriptions under your tenant id.

`Get-AzSubscription`

Select the subsciption you want to use. The name is "orqa" and the TenantId is "30501cfe-a519-4f0d-8cf2-183b1b39261f".

`Select-AzSubscription orqa`

You are now connected!