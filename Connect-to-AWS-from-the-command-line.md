You can download the AWS Command Line Interface to interact with AWS (e.g. create resources) from the command line. 

# Install AWS CLI

## Windows

Download and run the AWS CLI installer: 

https://awscli.amazonaws.com/AWSCLIV2.msi

Check the installation has worked. Open powershell and type command:

`aws --version`

## Mac

Easiest way is to use Homebrew. 

Install Homebrew:

``/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"``

If you already have Homebrew installed, ensure it's updated:

``brew update`` 

Install the AWS CLI:

``brew install awscli``

Verify installation:

``aws --version``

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

You can define multiple profiles to switch between AWS accounts.

Within the orqa AWS Organisation there are 3 accounts:
* scoring
* development
* production

So you can define 3 profiles in your .aws/config and .aws/credentials files.

.aws/config
```
[default]
region = eu-west-2

[profile scoring]
region = eu-west-2

[profile development]
region = eu-west-2

[profile production]
region = eu-west-2
```

.aws/credentials
```
[default]
aws_access_key_id = AWS_ACCESS_KEY_ID_default
aws_secret_access_key = AWS_SECRET_ACCESS_KEY_default

[scoring]
aws_access_key_id = AWS_ACCESS_KEY_ID_scoring
aws_secret_access_key = AWS_SECRET_ACCESS_KEY_scoring
aws_session_token = AWS_SESSION_TOKEN_scoring

[development]
aws_access_key_id = AWS_ACCESS_KEY_ID_development
aws_secret_access_key = AWS_SECRET_ACCESS_KEY_development
aws_session_token = AWS_SESSION_TOKEN_development

[production]
aws_access_key_id = AWS_ACCESS_KEY_ID_production
aws_secret_access_key = AWS_SECRET_ACCESS_KEY_production
aws_session_token = AWS_SESSION_TOKEN_production
```

You can get the credentials by logging into the AWS access portal for orqa:
https://d-9c677fbc66.awsapps.com/start

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/fb6f2165-6b3a-4787-9dc1-6711ddc0d4e7)


You will have to update these credentials periodically as they are per session, not permanent. 

List profiles from the command line:

`aws configure list-profiles`

List your current profile:

`aws configure list`

Get caller identity for current profile:

`aws sts get-caller-identity`

Switch to a different profile using the AWS_PROFILE environment variable:

Windows Powershell:
`$Env:AWS_PROFILE="profile_name"`

Linux:
`export AWS_PROFILE=profile_name`

# Example usage

## List EC2 instances

`aws ec2 describe-instances`

## List S3 buckets

`aws s3 ls`