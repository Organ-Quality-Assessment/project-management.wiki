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

`curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh\n`

Start Fn server:

`fn start`

It should be running at: http://localhost:8080

If you get the following error it probably means you are not running docker desktop:

> The command 'docker' could not be found in this WSL 2 distro.
> We recommend to activate the WSL integration in Docker Desktop settings.

> For details about using Docker Desktop with WSL 2, visit:

> https://docs.docker.com/go/wsl2/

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

The code in the Angular app that calls the model looks like this:

`let modelUrl = 'http://localhost:8080/invoke/01HAFWF12MNG8G00GZJ0000002'`

`return this.http.post(modelUrl, base64result, {headers: headers})`

`.subscribe({...})`

First, need to modify our function to have the expected return fields in the http response.

> {
>               "name" : xxx,
>               "prediction": xxx,
>               "R": xxx,
>               "G": xxx,
>               "B": xxx,
>               "rbg_feature": xxx,
> }

`response_data=json.dumps(
            {"name": "Random", "prediction": random.randint(1,4), "R": 142, "G": 98, "B": 64, "rgb_feature": -0.02})`

Now, need to redeploy our function to the app:

`fn --verbose deploy --app pythonapp --local`

And invoking the function now gives the response we expect:

`fn invoke pythonapp pythonfn`

`{"name": "Random", "prediction": 2, "R": 142, "G": 98, "B": 64, "rgb_feature": -0.02}`

I am still not able to call the model from Angular.

Can debug using console.log in the angular code:

`console.log("Debug message")`

The output will not appear in your terminal. If you left-click on the webpage and select "Inspect", you will see the console.

Now I see the error message:

`Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource at http://localhost:8080/invoke/01HAFWF12MNG8G00GZJ0000002. (Reason: CORS header ‘Access-Control-Allow-Origin’ missing). Status code: 200.`

Need to add the following headers in the POST request:

`let headers = new HttpHeaders().set('Access-Control-Allow-Origin',"http://localhost:8080/")`

Still doesn't work.

Actually, it should not be added to the header of the POST request, but to the header of the server response in the function.

`headers={"Content-Type": "application/json", "Access-Control-Allow-Origin": "*"}`

# Set up the function on Oracle cloud

## Set up the function application

Go to Developer Services > Functions > Applications on the Oracle cloud menu

Oracle cloud functions are based on the Fn project, so the set-up should be similar to the previous section.

Create a new application, give it a name, specify VCN and subnet. Shape must be GENERIC_X86.

Open the cloud shell

Use the context for your region:

`fn list context`
`fn use context uk-london-1`

Update the context with the functions compartment id:

`fn update context oracle.compartment-id ocid1.compartment.oc1..aaaaaaaahtipcxfxn5zjxz5rg4lxkalewg2uaez52ztxbwquercrffin23ja`

Provide a unique repository name prefix to distinguish your function from other peoples. I have used the prefix orqa so the image path for a 'hello' function is '<region-key>.ocir.io/<tenancy-namespace>/orqa/hello:0.0.1'

`fn update context registry lhr.ocir.io/lrrho0j0b1ox/orqa`

Generate an auth token which is your password for docker login. You do this on your oracle profile under Auth Tokens. The token will be shown only once, copy it somewhere and keep it safe.

Log in to the registry using your Auth Token as password:

`docker login -u 'lrrho0j0b1ox/oracleidentitycloudservice/robin.nandi@ncl.ac.uk' lhr.ocir.io` 

Verify your set up by listing applications in the compartment:

`fn list apps`

> NAME                    ID
> fm_run_kidney_LR_model  ocid1.fnapp.oc1.uk-london-1.aaaaaaaajejihlrrn4frrsox5hyaofwvbbfwnkpnuxsts452rq2htbxln4ra
> fn_test                 ocid1.fnapp.oc1.uk-london-1.aaaaaaaan2jfmwoxy2ls6vorc2z7z4c5vrxbu5k6pvcegdyrk6lb5stahjoq
> random                  ocid1.fnapp.oc1.uk-london-1.aaaaaaaabwum4s5chqropyqvmhwhrxsklnflogxrefmfwohkq5ib6ldngg2a
> watch-bucket            ocid1.fnapp.oc1.uk-london-1.aaaaaaaaifacxzufv3mk2c5br5aatqer5az5gqjjlgmbnfpsxwnd6ahnwgbq

## Create, Deploy and Invoke your function

Generate a hello world boilerplate function called randomfn:

`fn init --runtime python randomfn`

Switch into the generated directory:

`cd randomfn`

You should see the 3 created files:

`func.py`
`func.yaml`
`requirements.txt`

Deploy your function:

`fn -v deploy --app random`

Invoke your function:

`fn invoke random randomfn`

`{"message": "Hello World"}`

Now update the function to the random function generated in the previous section by copying this line into func.py:

`return response.Response(
        ctx, response_data=json.dumps(
            {"name": "Random", "prediction": random.randint(1,4), "R": 142, "G": 98, "B": 64, "rbg_feature": -0.02}),
        headers={"Content-Type": "application/json", "Access-Control-Allow-Origin": "*"}
    )`

Redeploy the function and invoke it to check that it works:

`fn -v deploy --app random`

`fn invoke random randomfn`

`{"name": "Random", "prediction": 4, "R": 142, "G": 98, "B": 64, "rbg_feature": -0.02}`

Now check that you can invoke the function using the endpoint (URL):

Find the endpoint:

`fn inspect function random randomfn`

Make a POST request:

`curl -X "POST" -H "Content-Type: application/json" <endpoint>`

I get a Not Authenticated error message:

`{"code":"NotAuthenticated","message":"Not authenticated"}`

You need to use oci to invoke the function with the endpoint:

`oci raw-request --http-method POST --target-uri <endpoint> --request-body ""`

This works from the cloud shell and I get the following response:

{
  "data": {
    "B": 64,
    "G": 98,
    "R": 142,
    "name": "Random",
    "prediction": 3,
    "rbg_feature": -0.02
  },
  "headers": {
    "Access-Control-Allow-Origin": "*",
    "Content-Length": "85",
    "Content-Type": "application/json",
    "Date": "Sun, 17 Sep 2023 18:31:33 GMT",
    "Fn-Call-Id": "01HAJ6JD5P1BT0E2RZJ00ATKZ9",
    "Fn-Fdk-Runtime": "python/3.9.16 final",
    "Fn-Fdk-Version": "fdk-python/0.1.60",
    "Opc-Request-Id": "7F4FCAA68E3D4255A2CAE855523518BB/01HAJ6JD5B00000000000C8Q1R/01HAJ6JD5B00000000000C8Q1S"
  },
  "status": "200 OK"
}

Now, how to call it from the angular app?

# Invoking the function from outside of Oracle

We raised an Oracle support ticket about this. It seems like a simple thing to want to do, but with no obvious way to do it.

Endpoints cannot be called without authentication, so the question is how can we pass the authentication?

Oracle support suggested setting up an intermediary service API between the app and the endpoint - either using an API gateway or a custom service. 

We examined 3 solutions:

1. Use an API gateway to pass credentials
2. Pass the credentials from the OrQA app (insecure)
3. Set up an intermediary API service to pass the request on to the endpoint

The API gateway did not work, or we could not find a way to make it work.

Pass the credentials in the request made by the Angular app:

# Other cloud providers

We examined other cloud providers, to see if it was any easier.

## AWS

Lambda is the way to create simple serverless functions in AWS.

Create a new Lambda funtion - give it a name "randomfn", an architecture "x86_64" and select a language "Python 3.11"

By default, it looks like this:

import json

def lambda_handler(event, context):
    # TODO implement
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }

Create a URL to call the function under Configuration.

You can choose an Auth type:

* AWS_IAM - Only authenticated IAM users and roles can make requests to your function URL.
* None - Lambda won't perform any IAM authentication on requests to your function URL. The URL endpoint will be public.

I chose None.

This gives me a function URL which I can call using CURL from my laptop:

`curl -X "POST" -H "Content-Type: application/json" <function URL>`

With response:

`"Hello from Lambda!"`

Replacing the default "Hello" function with my random model:

`json.dumps({"name": "Random", "prediction": random.randint(1,4), "R": 142, "G": 98, "B": 64, "rbg_feature": -0.02})`

Click deploy and then invoke the function again:

`{"name": "Random", "prediction": 3, "R": 142, "G": 98, "B": 64, "rbg_feature": -0.02}`

Much easier!

Now let's make it more complicated. We want to send an image in the http POST request and the function to process that image. Let's say it should return height, width and number of pixels.

The image can be encoded as a base64 string:

![Liver Image](https://imgur.com/y88u5kB)

`import base64`
`import io`
`# Convert image to byte stream`
`b = io.BytesIO()`
`image.save(b, 'jpeg')`
`im_bytes = b.getvalue()`
`# encode using base64`
`img = base64.b64encode(im_bytes)`

byte string:

> b'/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAs...
> ...5FKWyM0rhYstOAKgefmq7vxVdpcE07hYtGQnrS+YiDnGap+ftHX8arTXQVevNCHY//9k='

And decoded as follows:

Python 
`load_bytes = io.BytesIO(base64.b64decode(byte_string.encode('utf-8')))`

Call the function from the command line with:

`curl -X "POST" -H "Content-Type: application/json" https://4fjxhtevbebav6t4tyuc7dvspi0daufk.lambda-url.eu-west-2.on.aws/ -d '{"data": "'$img'"}'`

Logging can be done in AWS and you can see the logs on the Monitor tab of the Lambda function.

My code is as follows:

`import json`
`import logging`
`logger = logging.getLogger()`
`logger.setLevel(logging.INFO)`

`def lambda_handler(event, context):`
     `# TODO implement`
     `logger.info(event)`
     `return {`
         `'statusCode': 200,`
         `'body': json.dumps({'prediction': 1})`
     `}`

So it prints the data in the http request, contained in "event", to the logs.

To use numpy (and other libraries which are not available by default) in a lambda function you need to use the layers functionality in AWS. There is a standard AWS provided layer: AWSSDKPandas-Python311.



## Azure

Azure Functions is the way to create a simple severless function in Azure.



## Google Cloud

Cloud Functions is the way to create a simple serverless function in Google Cloud.

Create a new project orqa.

Search for cloud functions and create a new one called randomfn.

You can make it a publicly avaiable function, or you can require authentication. I made mine public. 

Select runtime Python 3.11 and edit the function inline then click deploy.

A URL is automatically created and can be called from the command line on your home computer.

`curl -X "POST" -H "Content-Type: application/json" https://europe-west2-orqa-399400.cloudfunctions.net/randomfn`

 
