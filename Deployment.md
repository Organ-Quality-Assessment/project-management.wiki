# Creating users with access only to specific resources

1. Create a federate user. In the Oracle interface go to Identity > Federation > OracleCloudIdentityService > Create user.
2. Create a group for that user, if you do not already have one. Go to Identity > Groups > Create group, e.g. 'NHSBT'. Add your user to this group.
3. A federated user requires the federated group to be mapped to the group you have just created. To do this, go to Identity > Federation and follow the link called 'Oracle Identity Cloud Service Console'. Click on Group Mappings on the left hand menu and add a new mapping. You may need to have created the group within the Oracle Identity Cloud Service Console first.
4. Create a policy that allows this group to have the required access. Go to Identity > Policies and create a policy.  You may need to create the policy atroot compartment level. For example, to provide someone with access to a single bucket (e.g. NHSBT), use these policies:

* Allow group NHSBT to inspect compartments in tenancy Row with I.D. Allow group NHSBT to inspect compartments in tenancy
* Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'} Row with I.D. Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'}
ß* Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'}

# Creating a cloud function

To ensure your code is stored under version code and that you can edit it via an IDE rather than the Oracle cloud shell, work locally in a new repo, or in the 'oracle-functions' repo. In this repo each function is in its own directory. You can see the standard files required in the examples in the repo. 'bucket-is-updated' is an example of a function that is triggered when an image is put in a particular bucket, and contains reference code for getting the details of the triggering event, getting an image from a bucket and doing some manipulation such as interacting with exif data. Once you are happy with your function, commit your code.

To deploy or update a function:

1. Open the Cloud Shell through the Oracle website
2. Change directory into the 'oracle-functions' directory or clone this repository and then change directory into it
3. If you already have the directory run git pull
4. Change directory into the one for the function you want to deploy
5. Deploy the function: fn -v deploy --app <application-name> e.g. fn -v deploy --app watch-bucket

# Creating an event triggered cloud function

1. Set up a function as above
2. Create an event triggered rule through the Oracle interface, in 'Rules'. In 'Event Matching' on the left hand menu, add an event type, e.g. 'Object - Create'. Add attribute types to point the rule at the correct resource, e.g. provide a compartment ID and bucket ID.
3. Create a dynamic group for your function. There is already one in the Development compartment called 'functions-dynamic group' that uses this rule to match all functions in the compartment `All {resource.type = 'fnfunc', resource.compartment.id = 'ocid1.compartment.oc1..aaaaaaaahtipcxfxn5zjxz5rg4lxkalewg2uaez52ztxbwquercrffin23ja'}`. You could be more specific if required.
4. Create a policy that allows the dynamic group to interact with objects in the required bucket(s), e.g. there is a policy called 'functions-bucket-policy' that contains these rules relating to objects, buckets and logs:

```
Allow dynamic-group functions-dynamic-group to manage objects in compartment Development where target.bucket.name='input-bucket' 
Allow dynamic-group functions-dynamic-group to manage objects in compartment Development where target.bucket.name='processed-bucket' 
Allow dynamic-group functions-dynamic-group to use log-content in compartment Development 
Allow dynamic-group functions-dynamic-group to manage buckets in compartment Development where target.bucket.name='input-bucket' 
Allow any-user to use log-content in compartment Development 
Allow dynamic-group functions-dynamic-group to manage buckets in compartment Development where target.bucket.name='images' 
Allow dynamic-group functions-dynamic-group to manage objects in compartment Development where target.bucket.name='images' 
Allow dynamic-group functions-dynamic-group to use cloud-shell in compartment Development 
Allow dynamic-group functions-dynamic-group to use functions-family in compartment Development
```

5. Trigger the function by putting a new object in the correct bucket and check to logs to see if the function runs. If you need to adjust the policies you may see an error message suggesting this issue.

# Creating an http endpoint for a cloud function

<https://docs.oracle.com/en-us/iaas/developer-tutorials/tutorials/functions/func-api-gtw/01-summary.htm>

1. Create a Gateway
2. Within the gateway create a deployment. The 'Path prefix' on the first page gets displayed to you once you have created the gateway. However, the path for the individual route never seems to get shown to you again so make sure to make a note of it. When asked to select a 'Backend type', select Oracle functions and select the required Application and Function. You may need to configure CORS, currently set to '*', but this may need adjusting in the future. For testing you can set this up with no authentication, although we may want to adjust this in the future if required.
3. Create the dynamic group and policy described in the link above.
4. To call the function, use the URL listed on the Gateway details page with the route you created above. You should provide JSON in the body for the function to access from the 'data' parameter.

# Interacting with cloud resources from Strapi or elsewhere

API documentation with examples from Python and Typescript SDKs.

# Deploying Angular client in a Container Instance

See client repo README

# Deploying Strapi into a Compute Instance

See strapi repo README

# Pointing a domain name at Angular client

We have purchased the orqa.uk domain from Google Domains and this is associated with a Google Workspace. We pay per user for this workspace so currently Kate is the only user. We will transfer ownership to the RSE gmail account shortly. Use the load balancer 'lb_2023-0328-1511' as a template. You will need a new load balancer for each container you want to make accessible via https.

Create a load balancer in the correct networks etc. At this point do not add a backend (you can only add compute instances as a back end at this stage):

![](./assets/load1.png)
![](./assets/load2.png)
![](./assets/load3.png)

After load balancer has been created, click 'Backend sets' on the left hand side, then 'Backends' > 'Add backends' > IP addresses > add the public IP address for the Container Instance.

You can log into Mark's Cloudlfare account (you may need to contact him for access) and view the DNS records already set up for the client and GitHub Pages site. To point this record at the Angular client, you can add the public IP for the load balancer (find this through Oracle's interface) to Cloudflare.  

![](./assets/load5.png)
![](./assets/load4.png)

Set up the required certificates.
Download from Cloudlfare: The 'certificate chain' is the 'root certificate' here: <https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/#cloudflare-origin-ca-root-certificate>. The other certificate and private key can be generated under SSL settings > origin server.

![](./assets/load6.png)

Add them to the load balancer as a 'Certificate service managed certificate'. Go to 'Certificates' in the left hand menu of the load balancer. There is a link to creating certificates, or you can go here: <https://cloud.oracle.com/security/certificates/overview?region=uk-london-1>. Click create a root certificate and then create certificate and paste in the details from the previous step.

This link might be useful: <https://www.ateam-oracle.com/post/load-balancing-ssl-traffic-in-oci>.

# Creating local access to SQL database

To create local access from the command line or MySQL Workbench, you need to configure the correct security list policies (within the VCN) and then create a load balancer to get a public facing IP. Mike Riley from Oracle provided an excellent walkthrough [here](https://github.com/Organ-Quality-Assessment/project-management/blob/main/MYSQL-NLB%5B49%5D.pdf)
