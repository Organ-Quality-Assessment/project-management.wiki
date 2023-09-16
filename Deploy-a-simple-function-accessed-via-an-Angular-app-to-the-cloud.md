This page contains instructions to deploy a simple function accessed via an Angular app to the cloud.

# Create the function and the app

## Create an Angular app with input and submit button - for this example use the orqa-client app

Clone the repository and run on your local machine using the instructions on the README

[orqa-client](https://github.com/Organ-Quality-Assessment/orqa-client)

## Create a function using the Fn project on your local machine

### Enable Hyper-V using PowerShell

Open a PowerShell console as Administrator & run the following command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

### Install docker

[Install Docker](https://docs.docker.com/desktop/install/windows-install/)

### Create a docker account

[Create a docker account](https://hub.docker.com/)

### Install Fn project - "The container native serverless framework"

Use Ubuntu Linux machine on Windows & install Fn

`curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh`

Start Fn server:

`fn start`

It should be running at: http://localhost:8080

Set context for local development environment:

`fn update context registry fndemouser`

### Create a function and deploy it on your local machine

Create your function - which I have done in python and called it pythonfn

`fn init --runtime python pythonfn`

This creates a directory 'pythonfn' with 3 files:
* func.py - contains your python function
* func.yaml - contains metadata
* requirements.txt - specifies the dependencies of your python function

Edit your python function to do something basic - mine generates a random number between 1 and 4

> import io
> import json
> import logging
> import random
>
> from fdk import response
>
>
> def handler(ctx, data: io.BytesIO = None):
>     name = "Random"
>     try:
>         body = json.loads(data.getvalue())
>         name = body.get("name")
>     except (Exception, ValueError) as ex:
>         logging.getLogger().info('error parsing json payload: ' + str(ex))
>
>     logging.getLogger().info("Inside Python Random function")
>     return response.Response(
>         ctx, response_data=json.dumps(
>             {"message": random.randint(1,4)}),
>         headers={"Content-Type": "application/json"}
>     )

### Create an app

`fn create app pythonapp`

### Deploy your Function to your App

`fn --verbose deploy --app pythonapp --local`

This generates docker container and deploys it

You can find the docker image:

`docker images | grep fndemouser`

You can also list the apps:

`fn list apps`

And find your function within the app:

`fn list functions pythonapp`

### Invoke your deployed function

Invoke with CLI:

`fn invoke pythonapp pythonfn`

Which gives the result:

`{"message": 2}`

Invoke with curl:

Get endpoint:

`fn inspect function pythonapp pythonfn`

Invoke function:

`curl -X "POST" -H "Content-Type: application/json" http://localhost:8080/invoke/01DJRP8FT8NG8G00GZJ0000002`

Which gives the same result:

`{"message": 2}`


## Use the angular app to call the function you have created and check that it works locally 

# Set up the services on Oracle cloud

# Deploy the function and the app to the cloud