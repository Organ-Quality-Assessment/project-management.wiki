User access for the orqa AWS Organisation is managed using IAM Identity Center. This creates a single sign on (SSO) for all users across the oragnaisation, rather than a login for each AWS account. Users can access resources across all AWS accounts according to the permissions they have been granted.

# User access

Login to the orqa AWS organisation here:
https://d-9c677fbc66.awsapps.com/start

You can see the aws accounts you have access to:

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/22643094-d82f-436b-9f27-4d724e9eafbd)

# Managing user access

You need to log into the root account to manage user access.

## Create a new user

## Create a new group

## xxx

# Organisations, Accounts, Users and Billing

An AWS Organisation contains all the resources used by the organisation. This can consist of multiple AWS accounts.

An AWS account is a grouping of resources - this can be done according to product (e.g. Savings, Mortgages) or environment (e.g. Development, Production) or department (e.g. Marketing, Finance) depending on what makes sense for the organisation. 

Users and Groups are used to control access to resources or accounts (groups of resources) within the organisation.

Billing is assigned to all accounts in the organisation according to the resources they use, but consolidated and paid according to the billing details in the root account.