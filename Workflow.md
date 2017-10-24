#### Pivotal Tracker
Pivotal Tracker is the software tool that is responsible for managing the development of a product.

#### Pull Request Model
When a feature is requested, make a new branch to implement the feature based off master.
Once the feature is completed, push the changes to a remote branch, and open a pull request.
The pull request can then be merged into the master branch if there are no conflicts.
Each pull request should represent a feature created in a Pivotal Tracker user story.

## Instructions
### Start a Pivotal Tracker user story
![Start Story](https://doc-0o-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/isf44v4n25rnqerc61d4rmefsiifd712/1508436000000/09853719915843817176/*/0B4FIEWBmm24pNHFjaWJwa3FhUmM)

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
![Find Github Branch](https://doc-10-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/7gbk27nod11e9bdolf38g1qu8h2g773r/1508436000000/09853719915843817176/*/0B4FIEWBmm24peUc4WERMam1pTnc)

**Open Pull Request**
![Pull Request](https://doc-0k-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/1cm4tkcfstfnc9egheroj4mh419bc914/1508436000000/09853719915843817176/*/0B4FIEWBmm24pbVV4UWRjajZ4Y1k)

**Naming Convention**

When creating a pull request, we are asked to name the pull request. This name,
more or less a sentence, should reflect what behavior that the pull request implemented,
or refactored. The names should also be written in future tense.

A good way to think about it is to use the following sentence below to create the name.
Do not add the "This PR will" to the actually name, just what comes after.

*This PR will ".....(name)""*

For example..

*This PR will "Implement an LED to indicate power in"*

**Create Pull Request**
![Create Pull Request](https://doc-10-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/a3g0mlv1nbdvbh9gjs2u0ci4rbucoe52/1508436000000/09853719915843817176/*/0B4FIEWBmm24pMUgtbVQ3aW5LYnc)

### Merge branch with master
Here, we are basically combining our changes from the 'feature branch' to our 'master branch'

**Merge Pull Request**
![Merge Pull Request](https://doc-08-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/qd33e90e0kj4fqktpok67hqacpq6t5c8/1508436000000/09853719915843817176/*/0B4FIEWBmm24peXhBWHFOXy1RUlU)

**Confirm Merge**
![Confirm Merge](https://doc-10-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/ojdgm249csobobge0ganrkjiqr7cms2b/1508436000000/09853719915843817176/*/0B4FIEWBmm24pa1drYXo2V0pOVEE)

**Delete Branch**

### Finishing up
**Click on `Finished` on the Pivotal Tracker user story**
![Finish Story](https://doc-14-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/i893as15507e5f1a6g0jcbmidp9ia2s3/1508436000000/09853719915843817176/*/0B4FIEWBmm24pVVo0TEZkSVY5dVE)

**Click on `Deliver` on the Pivotal Tracker user story**
![Delivery Story](https://doc-0g-7c-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/soqjchplq56voesn0ihl7cv4gcguvkau/1508436000000/09853719915843817176/*/0B4FIEWBmm24pd1A5ZFJvWklINGc)

Remember to checkout master and pull down newly merged changes when beginning
a new feature.
```
git checkout master
git pull
```