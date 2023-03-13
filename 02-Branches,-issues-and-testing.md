As this is a large, collaborative project with medical applications we are asking all contributors to adhere to some common software engineering best practices. Given this project may result in a commercial and medical production it is even more important to follow these practices to create an audit trail of decisions and development.

## Branches

When we deploy this project we use two different environments: production (publicly accessible and not for testing) and staging (for research team use). We will use branches to map our development work onto these environments. You can read more about using branches effectively [here](https://nvie.com/posts/a-successful-git-branching-model/).

 ### Main
 The main branch should only be used for production ready code that has been tested and is stable. This branch should not be deleted. Only changes from the dev branch should be merged onto main, and a pull request should be used to do this, with a review requested from at least one other member of the project team. You should use the pull request template to create this pull request, describing what changes you have made and how they have been documented and tested. Merging onto main is subject to any relevant status checks passing, for example tests or GitGuardian.

 ### Dev
 The dev branch should be used for code ready to be deployed to the staging cloud environment. This branch should not be deleted. It should be well tested and stable and considered ready for internal use within the project team. You should work on branches created from dev, and merge back onto dev when you are ready. It is worth making regular merges from dev onto your branch to make sure you have other people's latest updates. Before merging onto dev you should merge any changes onto your branch and resolve any conflicts. Merging onto dev is subject to pull requests and status check as described above.

 ### Feature branches
When working on new updates or features you can create a branch from dev to work on. This might correspond to a particular issue or group of issues. You can have as many branches as you need and delete branches when you no longer need them.

## Issues
Git uses the term 'issues' to describe not only problems with the code but *all* development tasks that need completing. You can create them within a repo on the GitHub website by clicking on the 'Issues' tab. This will be how we create an audit trail of what work was completed, how it was done, and by whom. You can use templates for issues and, at a minimum should always use the bug issue template for problems you find. You can see examples of issues being used within the orqa_image_grading_client repo.

When you work on an issue you should assign it to yourself and 'tag' that issue in your commit message by including a hash and the issue number, e.g. `start implementing log in page for #3` or `complete bug fix for #5`. When anyone looks at an issue they will see what commits you have made to work on it. When an issue is completed you can close the issue. You can use labels, milestones (organise issues around deadlines) and projects (view issues and notes on a kanban style board) to organise issues if you would like. These are all freely available within GitHub.

You may wish to add notes to an issue before or during your work on it. For example, I might see an issue assigned to a colleague and add a useful link to a tutorial in case it is helpful. You can add notes on how you implemented something so you can refer back to it in the future (you can still view issues even after they have been closed). You can discuss how to implement an issue within the issue comments and by tagging a colleague by using an `@` sign before their name. This notifies someone you would like their input.

## GitHub Actions
GitHub Actions enable you to define event driven code that happens on actions such as pushing or pulling to all or specific branches. We will use these for tests, linting and deployment where possible.

## Testing
Where applicable all code should be well tested. There is a preference for automated testing using GitHub Actions where possible to ensure that code cannot be merged onto dev and main with failing tests. Use a linting tool such as [Black](https://pypi.org/project/black/) to ensure all code is correctly formatted, again put a linter in a GitHub Actions to ensure it always runs against pull requests to main and dev. Effective error handling should mean users can determine what has gone wrong if, for example, a model fails.

## Automated deployment
Where possible, use GitHub Actions to automate deployment to the appropriate environment.

## Documentation
Code should be well documented throughout. README files should be included and use a similar structure to the template included in the wiki. Any additional documentation about how components work can be collected in this wiki. Documentation should be up to date before merging onto the dev branch. This will be particularly important with regards to the models we create and we may wish to develop a template for this documentation (e.g. including what input the model expects and what result should be produced).