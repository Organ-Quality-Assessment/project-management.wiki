This page contains instructions to deploy a simple function accessed via an Angular app to the cloud.

# Create the function and the app

## Create an Angular app with input and submit button - for this example use the orqa-client app

Clone the repository and run on your local machine using the instructions on the README

[orqa-client](https://github.com/Organ-Quality-Assessment/orqa-client)

## Create a function using the Fn open source project installed on your local machine

### Enable Hyper-V using PowerShell

Open a PowerShell console as Administrator & run the following command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

### Install docker

[Install Docker](https://docs.docker.com/desktop/install/windows-install/)

### Create a docker account

[Create a docker account](https://hub.docker.com/)

* Use the angular app to call the function you have created and check that it works locally 

# Set up the services on Oracle cloud

# Deploy the function and the app to the cloud