The purpose of this wiki page is to guide you on how to create a new Notebook session on Oracle cloud. 

A notebook session is used to run python notebooks that can interact with GitHub (e.g. push/pull the latest model code) and interact with Oracle (e.g. retrieve the images from cloud storage).

You will need to do this once for any model development work you want to do on the project. Once your notebook session is set up and linked to your GitHub account, you can use it for model development. There will be one notebook session per developer.

# Create new notebook session

To create a new notebook session, go to:

Data Science (Compartment) > OrQA Models (Project)

And click on the "Create notebook session" button.

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/8d69f058-b393-4108-b395-65864f7255e4)

Give it a name that identifies it as yours, e.g. your name or your username. It will take some time to create, but once this is done you will see it in the list of Notebook sessions.

# Clone git repository

Open a terminal within your notebook session by clicking on Terminal in the launcher.

Create a public-private key pair for authentication to github by typing `ssh-keygen` in the terminal. Go for the default options and no passphrase.

This should create two files in the `.ssh/` folder: `id_rsa` (the private key) and `id_rsa.pub` (the public key).

Add the public key to your github profile by going to Settings > SSH and GPG Keys on github. Click on the "Add new SSH key" button.
 
![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/5fac74ca-80b3-44ba-a896-b5306308e71b)

Give your ssh key a name and paste in the contents of your public key file `id_rsa.pub` in your notebook session.

Hint: you can get the contents of your public key file using `cat .ssh/id_rsa.pub` in the terminal and copying and pasting the output.

You can now clone the repository from the terminal:

`git clone git@github.com:Organ-Quality-Assessment/Automated-Organ-Assessment.git`

Go into the repository you have just cloned:

`cd Automated-Organ-Assessment`

By default, you will be in the `main` branch of the repository. Switch to the `dev` branch with:

`git checkout dev`

You should now be able to see the files in the repository on the left-hand sidebar. Click on them to open them.

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/1ff889ea-a6c7-4fdb-a158-3389127a2b7c)

# Conda environment

Here is some Oracle cloud documentation that might help:

https://docs.public.oneportal.content.oci.oraclecloud.com/en-us/iaas/data-science/using/conda_installing.htm

The key command is:

`odsc conda install --s <slug>`

I have used `tensorflow28_p38_cpu_v1` as the slug.

This should set up the conda environment in:

`/home/datascience/conda`

You can now select the environment from the drop-down menu in the top right corner of the notebook.

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/c5a4c113-ea34-40ea-b796-8298becedb52)
