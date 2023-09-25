The issue with the Fn Server that I have running on AWS is that it doesn't use HTTPS, so when I connect via the browser I get the following error (you can right-click on the browser page and click Inspect and select the Console tab to see the errors):

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/28e15f42-9673-483b-a649-ecb7e8197071)

The issue is that the web page (orqa-client) is using HTTPS while the model (Fn Server), which the web page calls, is using HTTP.

While the app works locally (http://localhost), it does not work on the website (https://transplant-dev.orqa.uk). As a side note, it is nice that you can just push to the dev or main branch of orqa-client and the app automatically updates through GitHub actions. We should do something similar for Fn Server when these have been set up. 

We need to put the dev Fn Server and the prod Fn Server behind HTTPS.

I have looked into Caddy to achieve this (https://caddyserver.com/). Could also go with the approach taken with Strapi on Oracle, where we have set up nginx and certbot as containers on the Strapi compute instance. Caddy looks nice because it auto-renews the Let's Encrypt SSL certificate.

Install docker & log in to docker.

`sudo service docker start`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/b5545022-073a-4acf-b730-50f104f988d2)

The service is active (running) but it says docker.service disabled.

`fn start` gives the following error:

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/b8e53177-e7fb-4c7f-a5e5-5244a9a640f2)

Create new docker group:

`sudo groupadd docker`

Before adding user to docker group:

`getent group docker`

> docker:x:991:

`awk -F':' '/docker/{print $4}' /etc/group`

`sudo usermod -aG docker ec2-user`

After adding user to docker group:

`getent group docker`

> docker:x:991:ec2-user

`awk -F':' '/docker/{print $4}' /etc/group`

> ec2-user

`sudo service docker restart`

`sudo service docker status`

`fn start` and run in the background. This means that the service is still running when you disconnect from the server.

You can do this by:
`fn start &`
or
`fn start`
ctrl-Z followed by `bg`

# Deploy to remote server

Create context:

`fn create context aws-ec2-prod --api-url https://fnserver.orqa.uk --registry robinnandi`

You can call the context whatever you like - I have gone for aws-ec2-prod. The api-url should be the URL of your server. The registry should correspond to your docker hub username.

Now you can deploy from your local machine without having to log in to the remote server.

To see a list of the contexts:

`fn list context`

To switch context:

`fn use context aws-ec2-prod`





