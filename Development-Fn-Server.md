Log in to the console of the Development AWS account within the orqa Organisation.

Go to EC2 instances, there should be one called Fn Server running.

To create a new one from scratch:
1. Click Launch instances
2. Fill in the form: Name: "Fn Server"; OS: Amazon Linux 64 bit; Instance type: t2.medium; Create key pair
3. Click launch instance & share the downloaded private key with the Development group

Log into the EC2 instance remotely using the private key.

ssh ec2@<ip_address> 

You can set up a shortcut in your `.ssh/config` file.

# Install Caddy web server

