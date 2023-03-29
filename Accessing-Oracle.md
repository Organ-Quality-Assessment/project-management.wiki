# Accessing Oracle

Going to the login page: https://www.oracle.com/cloud/sign-in.html?redirect_uri=https%3A%2F%2Fcloud.oracle.com%2F

Give the cloud account name 'orqa', this is our tenancy name. Click next, and then continue. You will get a page asking for your username or password.

# Navigating the Oracle Cloud Console

## Accessing Data Science Provision

Once logged in, click on the 'burger' three line drop down menu in the top left corner. Select Analytics & AI. Under the Machine Learning category, select Data Science.

You should be able to view the project 'OrQA_Models'. If you cannot, check that you are in the compartment 'DataScience' by changing the drop down menu on the left hand side of the page.

Click on the OrQ_Models project, and you will land on the Notebook sessions page. From here, if you select the MachineLearningWorkbooks notebook instance it will open a virtual machine running a jupyter notebooks session in a new window. From here you can begin to train and test models. 

## Accessing Storage Buckets

Once logged in, click on the 'burger' three line drop down menu in the top left corner. Select Storage. Under Object Storage and Archive Storage select Buckets.
Here, you should be able to see buckets available to you (there will be a TrainingImageStorage bucket pre-set up with pilot data inside as a starting point). You can click on the bucket to view the contents. You can create a new bucket if you wish, and upload data.