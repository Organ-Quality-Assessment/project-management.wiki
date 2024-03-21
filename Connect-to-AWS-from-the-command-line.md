You can download the AWS Command Line Interface to interact with AWS (e.g. create resources) from the command line. 

# Install AWS CLI

## Windows

Download and run the AWS CLI installer: 

https://awscli.amazonaws.com/AWSCLIV2.msi

Check the installation has worked. Open powershell and type command:

`aws --version`

## Linux

To install the AWS CLI:

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

To update the AWS CLI:

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli --update
```

Check the installation has worked:

`aws --version`

# Set AWS access credentials

Set the access crednetials using the `.aws/config` and `.aws/credentials` files.

.aws/config
```
[default]
region = AWS_REGION
```

.aws/credentials
```
[default]
aws_access_key_id = AWS_ACCESS_KEY_ID
aws_secret_access_key = AWS_SECRET_ACCESS_KEY
```

# Example usage

## List EC2 instances

## List S3 buckets