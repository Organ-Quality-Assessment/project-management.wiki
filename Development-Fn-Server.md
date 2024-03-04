# Context

The models are deployed using Fn Project (https://fnproject.io/) which is an open source, container-native, serverless platform.

The Development Fn Server runs on an EC2 instanace in the Development account on AWS.

Models are deployed as serverless functions which are accessed via a HTTPS POST request.

So far we have 2 models:
* liverfn
* kidneyfn

# Set up the Development Fn Server

## Create an EC2 instance  

Log in to the console of the Development AWS account within the orqa Organisation.

Go to EC2 instances, there should be one called Fn Server running.

To create a new one from scratch:
1. Click Launch instances
2. Fill in the form: Name: "Fn Server"; OS: Amazon Linux 64 bit; Instance type: t2.medium; Create key pair
3. Click launch instance & share the downloaded private key with the Development group

Log into the EC2 instance remotely using the private key.

ssh ec2@<ip_address> 

You can set up a shortcut in your `.ssh/config` file.

## Install Caddy web server on the EC2 instance

## Install Fn Server on the EC2 instance

## Test the Fn Server

