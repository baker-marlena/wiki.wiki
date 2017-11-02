## Centralized Workflow
* One repository, all contributors have ownership. Anyone can write to the repo. 
* If two people are working separately and one pushed their changes to master, the other needs to pull down those changes and rebase before being able to push.
* Merge conflict nightmare. 
* [Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows#centralized-workflow)

## Forking 
* Contributors must fork and clone repo to work on it, no write access to the main repo. 
* Changes are submitted and merged via pull requests. 
* No one writes directly to master. 
* [Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)

## Feature Branch
* A new branch is made from master for each feature. 
* The feature branch is usually tested, reviewed, or both before being merged into master.
* [Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

## Gitflow
* Two 'master' branches. Master and development. 
* Development tracks features via feature branching. 
* Master tracks release versions via merging in development. 
* [Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

## Pull Requests
* In addition to being necessary for forking workflow, pull requests can be used as a check in before merging feature branches. 
* Submitting a pull request allows another developer to review code before confirming the merge. 

## Combining Workflows
* Personally, I'm a fan of Gitflow with pull requests.
* Different contributors might have different workflows, like a core team doing branching and outside contributors using forking. 
* Consider your team and your project needs and git appropriately.