# Creating users with access only to specific resources
1. Create a federate user. In the Oracle interface go to Identity > Federation > OracleCloudIdentityService > Create user.
2. Create a group for that user, if you do not already have one. Go to Identity > Groups > Create group, e.g. 'NHSBT'. Add your user to this group.
3. A federated user requires the federated group to be mapped to the group you have just created. To do this, go to Identity > Federation and follow the link called 'Oracle Identity Cloud Service Console'. Click on Group Mappings on the left hand menu and add a new mapping. You may need to have created the group within the Oracle Identity Cloud Service Concole first (**TBC**). 
4. Create a policy that allows this group to have the required access. Go to Identity > POlicies and create a policy.  You may need to create the policy atroot compartment level. For example, to provide someone with access to a single bucket (e.g. NHSBT), use these policies: 

* Allow group NHSBT to inspect compartments in tenancy	Row with I.D. Allow group NHSBT to inspect compartments in tenancy
* Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'}	Row with I.D. Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'}
ß* Allow group NHSBT to use object-family in compartment Development where all {target.bucket.name='NHSBT'}

# Creating a cloud function

# Creating an event triggered cloud function

# Creating an http endpoint for a cloud function
https://docs.oracle.com/en-us/iaas/developer-tutorials/tutorials/functions/func-api-gtw/01-summary.htm 

1. Create a Gateway
2. Within the gateway create a deployment. The 'Path prefix' on the first page gets displayed to you once you have created the gateway. However, the path for the individual route never seems to get shown to you again so make sure to make a note of it. When asked to select a 'Backend type', select Oracle functions and select the required Application and Function. You may need to configure CORS, currently set to '*', but this may need adjusting in the future. For testing you can set this up with no authentication, although we may want too adjust this in the future if required. 
3. Create the dynamic group and policy described in the link above.
4. To call the function, use the URL listed on the Gateway details page with the route you created above. You should provide JSON in the body for the function to access from the 'data' parameter. 

# Interacting with cloud resources from Strapi or elsewhere
API documentation with examples from Python and Typescript SDKs.