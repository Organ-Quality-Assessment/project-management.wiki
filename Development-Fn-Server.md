# Context

The models are deployed using Fn Project (https://fnproject.io/) which is an open source, container-native, serverless platform.

The Development Fn Server runs on an EC2 instanace in the Development account on AWS.

Models are deployed as serverless functions which are accessed via a HTTPS POST request.

# Set up the Development Fn Server

## Create an EC2 instance  

Log in to the console of the Development AWS account within the orqa Organisation.

Go to EC2 instances, there should be one called Fn Server running.

To create a new one from scratch:
1. Click Launch instances
2. Fill in the form: Name: "Fn Server"; OS: Amazon Linux 64 bit; Instance type: t2.medium; Create key pair
3. Click launch instance & share the downloaded key with the Development group

You should now see the instance running on the AWS console under "EC2 > Instances".

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/1f1c6256-f294-4c94-98d6-d9f2554c9d7e)

If you click on the instance, you will see details such as the IP address required for connection. You can also manage the state of the instance from here with "Insatance state" to stop, start, reboot or terminate the instance.

## Connect to EC2 instance

SSH into the EC2 instance using the IP address and the key.

`ssh -i .ssh/config/<key_name>.pem ec2-user@<ip_address> `

You can set up a shortcut in your `.ssh/config` file.

```
Host fn-server-dev
    HostName <ip_address>
    User ec2-user
    Port 22
    IdentityFile ~/.ssh/<key_name>.pem
```

Then you can connect to the fn server with a simpler command:

`ssh fn-server-dev`

## Install Caddy web server on the EC2 instance

Caddy server (https://caddyserver.com/) provides a web server with automatic SSL, no need to renew certificates.

`sudo dnf install 'dnf-command(copr)'`

`sudo dnf copr enable @caddy/caddy`

`sudo dnf install caddy`

EDIT: Unfortunatley this repo (EPEL) is not available on Amazon Linux 2023. So I am using Amazon Linux 2 instead.

`sudo yum install yum-plugin-copr`

`sudo yum copr enable @caddy/caddy epel-7-$(arch)`

`sudo yum install caddy`

See: http://www.asheiduk.de/post/install-caddy-on-amazon-linux-2/

Verify the installation by checking the caddy version:

`caddy version`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/aa98eb3d-c8b4-4ec5-bf95-9cd59c9f1e0d)

Edit the Caddyfile at `/etc/caddy/Caddyfile` to enable SSL:

* Replace the :80 with your domain name fnserver-dev.orqa.uk
* Uncomment the reverse_proxy line

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/75afef3d-6c77-4f38-bc86-1874fe70b9b5)

Start caddy service:

`sudo systemctl start caddy`

Check the status of the caddy service:

`sudo systemctl status caddy`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/991cf166-35e9-40e0-b012-4f6c16aee8e0)

## Install Docker on the EC2 instance

On the EC2 instance install docker from the repository:

`sudo dnf install docker`

EDIT: Docker is not supported on RHEL (only podman). So I will use Amazon Linux 2.

Start the docker service:

`sudo systemctl start docker`

Check the status of the docker service:

`sudo systemctl status docker`

If it is running fine, the status should look like this:

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/cf859674-515c-448d-b65d-7df2a75391b6)

## Install Fn on the EC2 instance

On the EC2 instance install fn with the following command:

`curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh`

Log in to docker:

`sudo docker login`

Enter the username and password of the docker account. Contact robin.nandi@newcastle.ac.uk for the credentials of the dockerhub account.

Start the fn server to run in the background:

`sudo fn start -d`

If you get the following error:

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/c69dfc96-a9e5-49ec-a354-6937924f88cf)

Create a docker group on Linux and add the ec2-user to that group:

`sudo groupadd docker`

`sudo usermod -aG docker ec2-user`

Then start the fn server:

`sudo fn start -d`

Note: On Amazon Linux 2, I have to run `sudo /usr/local/bin/fn start -d` as fn is not automatically in the path for sudo.

## Create an app called "pythonapp"

Create an app called "pythonapp" on the Fn server:

`fn create app pythonapp`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/0249596b-eac0-457c-bc2a-5f8d17740a1b)

Verify that it is there by listing apps:

`fn list apps`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/c4916f52-4aa3-4718-87cc-81a76c03608d)

## Test the Fn Server

Check the fn version - should show both client and server versions.

`fn version`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/0ff9cb1c-a9ff-4a34-8d6e-cae3f0530e14)

List the apps in fn:

`fn list apps`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/95b661c4-af20-42c7-8714-58868a89fd24)

List the functions within the app pythonapp:

`fn list functions pythonapp`

## Update Cloudflare 

Update the A record in Cloudflare to link the new IP address with the domain fnserver-dev.orqa.uk. 

You will need to create a Cloudflare account and contact mark.turner@newcastle.ac.uk to request to be added to his account for orqa.uk.

# Investigating issues on the development Fn Server

Try restarting docker:

`sudo systemctl restart docker`

Try restarting Fn Server:

`sudo fn stop`

`sudo fn start -d`

Check the deployed functions:

`fn list functions pythonapp`

# Deployment to Fn Server

Deployment of models as serverless functions to the Development Fn Server is done automatically by a GitHub action in the model repository.

Currently there are two models deployed:

* [liverfn](https://github.com/Organ-Quality-Assessment/liverfn) 
* [kidneyfn](https://github.com/Organ-Quality-Assessment/kidneyfn)

The GitHub action performs the following steps to deploy the model:

1. Install the fn CLI: `curl -LSs https://raw.githubusercontent.com/fnproject/cli/master/install | sh`
2. Log in to docker hub: `echo "${{ secrets.DOCKER_PASSWORD }}" | docker login --username ${{ secrets.DOCKER_USERNAME }} --password-stdin`
3. Check the ID of the model e.g. `fn inspect function pythonapp liverfn`
4. Deploy the model `fn deploy --verbose --app pythonapp`

The trigger for deployment is a push to the dev branch of the repo. Alternatively, you can go to GitHub and manually re-run the action.
