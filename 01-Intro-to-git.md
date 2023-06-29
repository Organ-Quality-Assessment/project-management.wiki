The instructions here focus on using the command line to interact with git in order to introduce the core concepts. You can also use the git features within your IDE (most common IDEs will have a git integration) or use a GUI such as GitHub Desktop.

## Linking a local machine to a GitHub account 

The first time you set up Git on your local machine, you will need to set up a key pair (you will keep the private key and give GitHub your public key) so that your computer can authenticate with GitHub. You only need to do this once per machine.

1. Use `ssh-keygen` to create a key pair on command line. Accept the default save folder. 

2. Copy the public key (go to the `.ssh` folder and open the `id_rsa.pub` file in a text editor, then highlight and copy). 

3. Upload the public key to GitHub (settings > ssh and gpg keys), paste the key you copied when requested.  

4. Set commit name and email address in the command line: `git config –global user.name “”`, `git config –global user.email “” `

## Clone a repository from GitHub 

You can get a local copy of a repo from GitHub by 'cloning'.

1. Go to the repository of interest on GitHub and click the green ‘ <> code’ button 

2. Copy the git repository address (in the form git@github.com:... ) 

3. `git clone git@github.com:...`  (use the repository address copied in the above step) 

4. Check the clone has worked with your file viewer, you should now have the repository files in a folder on your local machine! 

## Change branch locally. 

In Git branches are a way to have different versions of your code. When you create a branch, you effectively take a snapshot of the current state of the code to work on. Branches are a key way to organise a group of people working collaboratively on a repo, and to organise code for development and production. You can read about how we are using branches to organise the development within this project in the next section of this wiki.

1. View branches available with `git branch`

2. Use `git checkout branchname` to switch to the branch you want swapping ‘branch name’ for the name you want 

e.g. switch back to main with `git checkout main`


## Committing and pushing your work to the remote repository 

When working locally your changes can be within three areas or states: your current working tree, your staging area and committed to your repository. 

![Staging diagram](assets/staging.svg)

When you first make a change that change is in your working tree and git is not tracking it. You can then tell git to track that file by adding it to your staging area. Te next step is to commit that change to your repository. Finally, you push what is in your repository to the remote on GitHub after making sure you have pulled any remote changes down to your local copy first. It is good practice got habitually pull changes each time you start working as well to make sure you stay up to date.

It is worth getting into the habit of committing regularly so that collaborators always have the latest version of your code and it is backed up should something happen to your laptop.

1. Make a local change 

2. `git status` to show the new change is untracked  

3. `git add filename `

4. `git commit filename –m “commit message here” `. NB: can use wildcards if you have multiple files to commit, eg. `git commit * -m “committing all changed files” `

5. `git status` to check this has worked.  

6. `git pull`  (pull remote changes before you push!) 

7. `git push `


## Create a new branch  

1. `git checkout –b newbranch` (replace newbranch with your chosen name)

2. `git push –set-upstream origin newbranch` 


## Restore a bad change  

1. `git status`  (show the changed file to identify where things are wrong) 

2. `git restore filename`  (replace with the filename you want to remove the error from) 

3. If you have accidentally added the wrong file and it is showing green, ready to be committed: 

`git restore –staged filename `

If you would like more information on using git, we teach from the Software Carpentries syllabus that you can find [here](https://swcarpentry.github.io/git-novice/01-basics/index.html).

## Merging
There are two main circumstances you might want to merge a branch: you want to update your feature branch from dev to get the latest changes from your collaborators (either so you can carry on working or in  advance of updating dev from your branch) or you have completed changes ready to be deployed to the staging cloud environment and want to merge onto dev.

To update your feature branch from dev:
1. `git checkout mybranch`
2. `git merge dev`

To update dev from your feature branch:
1. Commit and push all your changes to ensure the remote repository is up to date
2. Go to the repo via the GitHub website. Click the pull requests tab on the top row and create a new pull request, asking to merge from your branch to dev. You should make sure to explain the comments what you have changed, confirm that there are no breaking changes, and that you have added/updated the documentation as necessary. When any checks have been completed you can then submit your pull request. The pull request should be approved by a colleague, you can add them as a reviewer when created the pull request if you like. If any status check fail that prevent the merge, keep working on your branch to fix them, and return to your pull request once you've pushed the fixes.

## Merging a specific change

Sometimes you may not want to merge the whole of a branch into the one you are working on, but you might want to get updates to relevant files (e.g. the ml_utils_ncl.py function updates). 

How to do this:

1. Ensure that git is tracking the remote branch you want changes from on your local machine. You can check what branches you are tracking locally in the command line with `git branch`, which will list the branches git knows. If you are missing the remote branch you need, you can start tracking it by checking out the remote branch `git checkout origin/branchname` 

2. Pull updates to the remote branch by checking out the branch and then doing a git pull. On the command line this is `git checkout branchname` then `git pull`, and return to your original branch with another checkout `git checkout originalbranchname`

3. Once in your working branch, you can pull the updates to specific files with a checkout of just those files: `git checkout remotebranchname filename1 filename2`

4. If you run `git status` in the command line you should now see the files that you wanted have updates and are added to your local branch. 

For a working run through to get the latest function updates from dev:

```
git checkout dev
git pull
git checkout mybranch
git checkout dev ml_utils_ncl.py
```


## PyCharm with git


1. In a non-git project: click VCS (version control system) in the top bar 

2. Select Enable Version Control Integration 

3. Select Git from the options for version control 

4. VCS in the toolbar will now change to ‘Git’, and give you access to common functions, committing, pushing, pulling etc. 

5. You can login to GitHub from PyCharm if you want to clone directly, or you can clone on the command line and open a project and it will see that git is being used. (The downside of the first option is that it gives access via a third party app so you may need permission from organisation owners). 

NB: if you open a project in PyCharm that was either cloned from git or that has already had a git repository initialised, PyCharm will detect this and automatically show you the git toolbars.