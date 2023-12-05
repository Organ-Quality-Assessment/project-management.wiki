# Model Deployment Guide

Models are deployed as serverless functions using Fn Project (https://fnproject.io/). This page is a guide on how to deploy models on orqa.

## How to install Fn Project

Prerequisites:
* Docker Desktop (https://www.docker.com/products/docker-desktop/)
* Docker Hub account (https://hub.docker.com/)

Windows/ Mac/ Linux

On Windows, enable Windows Subsystem for Linux (WSL) which allows you access a Linux terminal on Windows.

Open a shell terminal

`curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh`

This will download and execute a shell script to install Fn Project.

The fn server can be started using:

`fn start`

You can find more info on the Fn Project Quick Start guide: https://github.com/fnproject/fn#quickstart

## What is Fn Project

Fn Project allows you to deploy functions to be called using a POST request to a URL.

Functions can be deployed locally (on your computer) or to the Fn Server (on the cloud).

Docker is used to containerise the functions so that they will run the same wherever they are deployed. In particular, they will have a specified version of python and python packages.

## Fn commands

Create an app:

fn 

## Model Structure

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

`fn deploy --app pythonapp`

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

Make your changes to the model. For this example, we will modify the inference function to add 0.6 rather than 0.5 to the model score.

List the fn apps locally:

`fn list apps`

If there are no apps, create one:

`fn create app pythonapp`

List the functions within your app:

`fn list functions pythonapp`

If you have just created your app, there will be no function in it yet.

Deploy the liverfn function locally to check that it works. Make sure docker desktop is running. Type the following command from within the directory of the function to be deployed:

`fn deploy --app pythonapp`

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
                "fnproject.io/fn/invokeEndpoint": "http://fnserver.orqa.uk:443/invoke/01HE5GXNQ2NG8G00GZJ0000002"
        },
        "app_id": "01HE5GTQ66NG8G00GZJ0000001",
        "created_at": "2023-11-01T13:24:47.458Z",
        "id": "01HE5GXNQ2NG8G00GZJ0000002",
        "idle_timeout": 30,
        "image": "robinnandi/liverfn:0.0.28",
        "memory": 1024,
        "name": "liverfn",
        "timeout": 30,
        "updated_at": "2023-11-10T10:20:15.875Z"
}
```

You have now deployed your function locally and are ready to test that it works.

## Testing your model deployment locally

There are two options for testing your function deployment locally.

* Option 1: Use curl to call the function and pass the image as an encoded string in the POST request
* Option 2: Use the orqa client running locally to upload an image

### Option 1

Convert the image you want to use for this test into a base64 encoded string.

## Pushing your model to github

Once you have tested your model deployment locally and are happy that it functions as expected, you are ready to deploy to the fn server.

This is done by pushing your code to the dev branch of your model repository. A github action is then automatically triggered to deploy to fn server.

Check which files you have changed within your model repo:

`git status`

Add any changed files to be staged for commit:

`git add func.py`

Commit the changes:

`git commit -m "changed func.py"`

Push the changes to the dev branch:

`git push dev origin`

The model will take a couple of minutes to deploy. It will then be available on the dev version of the orqa app (https://transplant-dev.orqa.uk/).