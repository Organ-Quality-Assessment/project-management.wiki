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
The func.py should not need to be changed when the model is updated. It should contain the outline of the steps that all models require i.e. unpack image, extract features, call inference function. The feature extraction and the inference function should be imported from another module. 

## How does model deployment work on orqa

In our case, the function we want to deploy is:
* Input: Image of a Liver or Kidney
* Process: Open image, extract features and run inference function
* Output: Predicted Score, RGB values

The python code needs to be written in the form of an Fn Project function.

The image is sent an a base64 encrypted string with a POST request to the function URL.

## Steps to deploy a model

If you are deploying a new model, you should create a new repository within the orqa github organisation. Automated deployment will have to be set up using github actions for each new repository.

If you are deploying changes to an existing model, the repository should already exist.

So far, we have 2 models and 2 corresponding repositories:
* Liver model - liverfn
* Kidney model - kidneyfn

Clone the repository:

`git clone git@github.com:Organ-Quality-Assessment/liverfn.git`

Make your changes to the model. For this example, we will modify the inference function to add 0.6 rather than 0.5 to the model score.

Deploy the function locally to check that it works. Type the following command from within the directory of the function to be deployed:

`fn deploy --app pythonapp`

List the functions in your pythonapp:

fn list 

## Testing your model

