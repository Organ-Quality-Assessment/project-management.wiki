# Model Deployment Guide

Models are deployed as serverless functions using Fn Project (https://fnproject.io/). This page is a guide on how to deploy models on orqa.

There are github actions set up to automatically deploy the models on a push to the dev branch of the model repositories.

Currently we have two model repositories:

* liverfn - Liver model
* kidneyfn - Kidney model

These repos are for the application of the model (or model inference). The code to build the model is contained in a separate repo.

To test the models before deployment you should run them on your local machine first. This requires you to install Fn project and go through a few steps to make sure the model works as expected. This guide covers the details of how to do that.  

## How to install Fn Project

Prerequisites:
* Docker Desktop (https://www.docker.com/products/docker-desktop/)
* Docker Hub account (https://hub.docker.com/)
* Windows/ Mac/ Linux computer

On Windows, enable Windows Subsystem for Linux (WSL) which allows you access a Linux terminal on Windows.

### Install WSL on Windows (skip to next section if on Linux or Mac)

Open a Powershell window as administrator.

Type the command:

`wsl --install`

You will need to enable virtualization for the wsl install to work - it is installing a Linux virtual machine.

On Windows 10 or 11 Pro this can be done with Hyper-V. Open Powershell as administrator and type the following command:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

On Windows 10 or 11 Home Hyper-V is not available. WSL should still work after enabling virtualization in the BIOS.

Reboot your computer and press F10 during the process to open the BIOS. Navigate to virtualisation option and change to "Enabled".

### Install Fn Project

Open a terminal and type the command:

`curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh`

This will download and execute a shell script to install Fn Project.

Docker Desktop is required to run the fn server so open docker desktop and make sure you are logged in.

The fn server can be started using:

`fn start`

If this does not work due to a docker error, you may need to enable wsl integration in docker desktop.

Go to Settings > Resources > WSL Integration in Docker Decktop and enable Ubuntu access.

You will need to close the linux terminal and open a new one, then fn start should work.

You can find more info on the Fn Project Quick Start guide: https://github.com/fnproject/fn#quickstart

## What is Fn Project

Fn Project allows you to deploy functions to be called using a POST request to a URL.

Functions can be deployed locally (on your computer) or to the Fn Server (on the cloud).

Docker is used to containerise the functions so that they will run the same wherever they are deployed. In particular, they will have a specified version of python and python packages.

## Fn commands

Create an app:

`fn create app pythonapp`

List functions in app:

`fn list functions pythonapp`

Inspect a function:

`fn inspect function pythonapp liverfn`

List contexts:

`fn list contexts`

Switch context:

`fn use context default`

Deploy function locally:

`fn --verbose deploy --app pythonapp --local`

## Structure of an Fn Project function

The structure of a Fn Project function in Python is:
```
liverfn <-- directory containing your Fn Project function
    func.py <-- python code which is executed when the function is called
    func.yaml <-- metadata for the function
    model.joblib <-- model file
    requirements.txt <-- python package versions required by the model
    template.py <-- python module containing the feature extraction and inference function 
```
The func.py should not need to be changed when the model is updated. It should contain the outline of the steps that all models require i.e. unpack image, extract features, call inference function. The feature extraction and the inference function should be imported from another module (template.py). 

## How does model deployment work on orqa

In our case, the function we want to deploy is:
* Input: Image of a Liver or Kidney
* Process: Open image, extract features and run inference function
* Output: Predicted Score, RGB values

The python code needs to be written in the form of an Fn Project function.

You can deploy the model locally for testing:

`fn --verbose deploy --app pythonapp --local`

Test that the function works as expected (see section below).

Once you are happy your model is working correctly, you can deploy to the fn server (dev) by pushing to the dev branch on github.

`git push origin dev` 

The push to dev automatically triggers a github action which deploys the function to the fn server.

## Steps to deploy a model

If you are deploying a new model, you should create a new repository within the orqa github organisation. Automated deployment will have to be set up using github actions for each new repository.

If you are deploying changes to an existing model, the repository should already exist.

So far, we have 2 models and 2 corresponding repositories:
* Liver model - liverfn
* Kidney model - kidneyfn

Clone the repository:

`git clone git@github.com:Organ-Quality-Assessment/liverfn.git`

Make your changes to the model.

List the fn apps locally:

`fn list apps`

If there are no apps, create one:

`fn create app pythonapp`

List the functions within your app:

`fn list functions pythonapp`

If you have just created your app, there will be no function in it yet.

Deploy the liverfn function locally to check that it works. Make sure docker desktop is running. Type the following command from within the directory of the function to be deployed:

`fn --verbose deploy --app pythonapp --local`

Now list the functions within your app again & you should see liverfn:

`fn list functions pythonapp`

```
NAME            IMAGE                           ID
kidneyfn        robinnandi/kidneyfn:0.0.20      01HET0E8AJNG8G00GZJ000001K
liverfn         robinnandi/liverfn:0.0.28       01HE5GXNQ2NG8G00GZJ0000002
```

Inspect the liverfn function to find its URL:

`fn inspect function pythonapp liverfn`

```
{
        "annotations": {
                "fnproject.io/fn/invokeEndpoint": "http://localhost:8080/invoke/01HE373S1RNG8G00GZJ0000002"
        },
        "app_id": "01HE370HDRNG8G00GZJ0000001",
        "created_at": "2023-10-31T15:54:52.856Z",
        "id": "01HE373S1RNG8G00GZJ0000002",
        "idle_timeout": 30,
        "image": "liverfn:0.0.25",
        "memory": 1024,
        "name": "liverfn",
        "timeout": 30,
        "updated_at": "2023-10-31T18:21:13.640Z"
}
```

You have now deployed your function locally and are ready to test that it works.

## Testing your model deployment locally

You should test your model deployment is working locally before deploying to the server.

There are two options for testing your function deployment locally.

* Option 1: Use curl to call the function and pass the image as an encoded string in the POST request
* Option 2: Use the orqa client running locally to upload an image

### Option 1

Convert the image you want to use for this test into a base64 encoded string using the follwing python code:

```
import os
import io
import base64
import json

filename = "Liver - 0017 - 02- anterior"
infile = os.path.join("C:\\Users\\plant\\Documents", filename + ".jpg")
outfile = os.path.join("C:\\Users\\plant\\Documents", "encodedStr" + filename + ".json")

image_file = open(infile, 'rb')
image_data = io.BytesIO(image_file.read())
im_bytes = image_data.getvalue()
encoded_image = base64.b64encode(im_bytes).decode('utf-8')

f = open(outfile, 'w')
f.write(json.dumps({"data": encoded_image}))
f.close()
```

Call the function from the command line using curl and passing your "encodedStr.json" file as data.

`curl -X "POST" -H "Content-Type: application/json" http://localhost:8080/invoke/01HE373S1RNG8G00GZJ0000002 -d @encodedStr.json`

Which gives result:

`{"prediction": 0.8049999999999999, "r": 104, "g": 66, "b": 59}`

### Option 2

Clone the orqa-client repository:

`git clone git@github.com:Organ-Quality-Assessment/orqa-client.git`

Go into the repo:

`cd orqa-client`

Switch to the dev branch:

`git checkout dev`

Install node (via nvm)

If you are on Windows, download & install Node Version Manager (nvm) from here: https://github.com/coreybutler/nvm-windows#readme

If you are on Mac or Linux, you can install it using a script with curl or wget:

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash`

`wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash`

Download and install VScode (https://code.visualstudio.com/download).

Using VScode open the orqa-client repo folder.

From the terminal within VSCode, install node v20 using nvm:

nvm install 20.9.0

Check the node version:

`node --version`

Install yarn package manager:

`npm install yarn --global`

Run the orqa client application:

`yarn start`

Navigate to `http://localhost:4200/` in your browser to use the application.

Temporarily edit the `src/app/environments/environment.ts` file to contain your local model deployment URL for testing.

Try uploading images to the orqa client and check you get the results you expect.

## Pushing your model to github

Once you have tested your model deployment locally and are happy that it functions as expected, you are ready to deploy to the fn server.

This is done by pushing your code to the dev branch of your model repository. A github action is then automatically triggered to deploy to fn server.

Check which files you have changed within your model repo:

`git status`

Add any changed files to be staged for commit:

`git add .`

Commit the changes:

`git commit -m "changed func.py"`

Push the changes to the dev branch:

`git push dev origin`

The model will take a couple of minutes to deploy. It will then be available on the dev version of the orqa app (https://transplant-dev.orqa.uk/).

## Common errors

* Have you typed the command correctly?

* Is docker desktop running?

* Have you started fn server locally with `fn start`?