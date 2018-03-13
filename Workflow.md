#### Pivotal Tracker
Pivotal Tracker is the software tool that is responsible for managing the development of a product.

#### Pull Request Model
When a feature is requested, make a new branch to implement the feature based off master.
Once the feature is completed, push the changes to a remote branch, and open a pull request.
The pull request can then be merged into the master branch if there are no conflicts.
Each pull request should represent a feature created in a Pivotal Tracker user story.

## Instructions
### Start a Pivotal Tracker user story
![Start Story](https://image.ibb.co/duAW2m/start_story.png)

### Check current working branch
```
git branch
```

### If on master, pull all changes from the remote repository
```
git pull
```

### Create a git branch for that particular story
```
git checkout -b <name-of-branch>
```

*examples*
```
git checkout -b uart-debug
git checkout -b add-spi-bistate-buttons
```

### After making changes, check what files are changed and the overall status of the branch.
```
git status
```

### Stage changes to be committed
For all files
```
git add .
```
For 1 file
```
git add <file-name>
```
*running* `git status` *will show the files that have been staged*

### Commit changes as they seem fit
```
git commit -m "<message explaining commit>"
```
*examples*
```
git commit -m "Implement UART terminal debugging"
git commit -m "Refactor SPI enable pin for pad buttons"
```

### Upon completion of the user story, push branch to github
```
git push -u origin <branch-name>
```
*after using the flag '-u', the local branch will be connected to the new
remote branch on github, so when pushing another commit on the same branch,*
`git push` *will suffice*

### Open a pull request
A pull request allows us to view the changes in the code in comparison to the master branch.
Common coding practices will have other engineers review the code, and test the code locally
to confirm that it works.

**Go to branches, button named 'Branch' located near the middle of the following screenshot.**
![Find Github Branch](https://image.ibb.co/mUq9oR/find_branch.png)

**Open Pull Request**
![Pull Request](https://image.ibb.co/buVyhm/click_pull_request.png)

**Naming Convention**

When creating a pull request, we are asked to name the pull request. This name,
more or less a sentence, should reflect what behavior that the pull request implemented,
or refactored. The names should also be written in future tense.

A good way to think about it is to use the following sentence below to create the name.
Do not add the "This will" to the actually name, just what comes after.

*This PR will ".....(name)"*

For example..

*This will "Implement an LED to indicate power in"* 

In the body of the pull request, it is nice to have instructions for testing, links to pivotal's stories involved, and any other useful information that may help a code reviewer understand the implementation.

**Create Pull Request**
![Create Pull Request](https://image.ibb.co/gQpPNm/create_pr.png)

### Merge branch with master
Here, we are basically combining our changes from the 'feature branch' to our 'master branch'

**Merge Pull Request**
![Merge Pull Request](https://image.ibb.co/crqaTR/merge_pr.png)

**Confirm Merge**
![Confirm Merge](https://image.ibb.co/cOE28R/confirm_merge.png)

**Delete Branch**

### Finishing up
**Click on `Finished` on the Pivotal Tracker user story**
![Finish Story](https://image.ibb.co/fdLW2m/finish_story.png)

**Click on `Deliver` on the Pivotal Tracker user story**
![Delivery Story](https://image.ibb.co/bXgSa6/deliver_story.png)

Remember to checkout master and pull down newly merged changes when beginning
a new feature.
```
git checkout master
git pull
```