## Overview: Project Workflow

We are currently using the Scrum methodology which constitutes of weekly sprints. Each sprint will constitute of a set of tasks \(new features, bug fixes or enhancements\) distributed among the developers.

Each development task will go through the following workflow:

1. **Development**: new code built on top of the latest stable codebase
2. **Testing**: developed code is  pushed to the staging environment for testing 
3. **Merging**: latest stable codebase is updated with the tested code

Once all the tasks for a specific sprint have been completed, we will package them in to a single release and deploy it to production. The following sections will describe how this workflow is implemented using Git.

We will also be using the Project feature on Github to update the progress. Each feature will be in one of the 4 stages:

1. **To do**:  feature has been created and assigned to a member.
2. **In Progress**: feature is under development
3. **Under Review**: feature has been completed and is waiting to be tested
4. **Tested**: feature has been tested and validated and is ready to be merged to the main codebase
5. **Done**:  feature has been merged into the latest stable codebase (i.e. `develop` branch)
6. **Released**: feature has been deployed to production (i.e. merged into the `master` branch)

Updating the status of a feature is restricted as follows:

1. **To do** -&gt; **In Progress**: Developer
2. **In Progress** -&gt; **Under Review:** Developer
3. **Under Review -&gt; Tested:** Project Owner
4. **Tested -&gt; Done**: Team Lead
5. **Done** -&gt; **Released**: Team Lead

## Branches & Tags



![image](https://user-images.githubusercontent.com/8964380/51367760-19c39c80-1aba-11e9-9bfe-bfb5d1097165.png)

#### Main Branches

Our workflow is composed of 2 main branches with an infinite timeline:

* The **origin/master** contains source code which always reflects a production-ready state
* The **origin/develop** contains source code which always reflects a state with the latest delivered development changes for the next release

When the source code in the `develop` branch reaches a stable point and is ready to be released, all of the changes should be merged back into `master` somehow and then tagged with a release number. How this is done in detail will be discussed further on.

Therefore, each time when changes are merged back into `master`, this is a new production release _by definition_. We tend to be very strict at this, so that theoretically, we could use a Git hook script to automatically build and roll-out our software to our production servers every time there was a commit on`master`.

#### Supporting Branches

Supporting branches  aid parallel development between team members, ease tracking of features, prepare for production releases and to assist in quickly fixing live production problems. These branches have a limited lifetime and will be removed eventually.

The different types of branches we may use are:

* Feature branches
* Release branches
* Hotfix branches

Tags will be used to create certain checkpoints in both the master and the release branch, we will be using the following notations: 

* release-&lt;version&gt;: for a release
* rc-&lt;version&gt;: for release candidate

## Setting up Remote Repository 

Make sure that the origin is always pointing to the main repository. This should be the case if you have followed guidelines in the [Project Setup](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Project-Setup) Wiki

To view all the remote repositories

```text
git remote -v
```

In the output below you can see that origin references the github repository

```text
origin   https://github.com/MarkdaleMGMT/transaction-methods.git (fetch)
origin   https://github.com/MarkdaleMGMT/transaction-methods.git (push)
```

If origin does not exist in the remote repositories, then add it as follows

```text
git remote add origin https://github.com/MarkdaleMGMT/transaction-methods.git
```

Otherwise, if the origin exists but is not setup correctly then type the following command 

```text
git remote set-url origin https://github.com/MarkdaleMGMT/transaction-methods.git 
```

Lastly, verify by listing all remote repositories as shown in the step above

## Feature branches

Feature branches are used to implement new functionality or make enhancements to existing functionality. 

All feature branches must follow certain rules:

1. Must branch off from `develop` 
2. Must merge back into `develop`
3. Branch naming convention **feature-\*** for new features, **enhancement-\*** for enhancements

#### Creating a feature branch

 When starting work on a new feature,  branch off from the **latest** `develop` branch.

```text
$ git fetch // fetch all updates to the repo
$ git pull develop //download the latest code from develop branch
$ git checkout -b feature-id develop     //switched to a new branch "feature-id"
```

Make the new branch remotely available

```text
$ git push -u origin feature-id                        // makes the new feature remotely available
```

Write code, commit regularly and test out your code.

```text
$ git add . && git commit  //adds all the changed files to commit and commits code
```

 When development on the feature is complete, merge the develop branch into the feature branch and then push your changes to the remote feature branch as stated below. Also, update the task status to **Under Review**

```text
$ git fetch
$ git merge origin/develop    //this makes sure that your code is 
$ git push //push local changes to the remote branch
```

The Project Owner will then test your changes in a staging environment. If feature is validated then the Project Owner will update the status to **Tested.** 

Finally, the Team Lead will then merge feature branch to the `develop` branch and update the status to **Done** as follows:

```text
$ git checkout develop             // change to the develop branch  
$ git pull                         // gets the updated code
$ git merge --no-ff origin/feature-id       // makes sure to create a commit object during merge
$ git push                         //push the develop branch to origin
```

At the end of the sprint the feature branch is deleted.

```text
$ git push --delete origin feature-id
```

## Release branches

Release branches support preparation of a new production release. They allow for last-minute dotting of i’s and crossing t’s. Furthermore, they allow for minor bug fixes and preparing meta-data for a release \(version number, build dates, etc.\). By doing all of this work on a release branch, the `develop` branch is cleared to receive features for the next big release.

Release branches must follow below rules:

1. Must branch off from `develop`
2. Must merge back into `develop` or `master` ; **this must be strictly done by the Team Lead**
3. Branch naming convention:  **release-\***

The key moment to branch off a new release branch from `develop` is when develop \(almost\) reflects the **desired state of the new release**. At least all features that are targeted for the release-to-be-built must be merged in to `develop` at this point in time. All features targeted at future releases may not—they must wait until after the release branch is branched off.

 It is exactly at the start of a release branch that the upcoming release gets assigned a version number—not any earlier. Up until that moment, the `develop` branch reflected changes for the “next release”, but it is unclear whether that “next release” will eventually become 0.3 or 1.0, until the release branch is started. That decision is made on the start of the release branch and is carried out by the project’s rules on version number bumping.

#### Creating a release branch \(Strictly done by Team Lead\)

Create a release branch from the develop branch for release version **&lt;version&gt;** \(e.g. release-1.2\)

```text
$ git checkout develop
$ git pull //get the latest codebase for the develop branch
$ git checkout -b release-<version> develop //Switched to a new branch "release-<version>"
```

Update the files to bump up the version number \(you can have a script to handle this \(e.g.bump-version.sh\) and commit the updates

```text
$ ./bump-version.sh 1.2  //Files modified successfully, version bumped to 1.2.
$ git commit -a -m "Bumped version number to 1.2" 
```

 This new branch may exist there for a while, until the release may be rolled out definitely. During that time, bug fixes may be applied in this branch \(rather than on the `develop`branch\). Adding large new features here is strictly prohibited. They must be merged into `develop`, and therefore, wait for the next big release

#### Finishing a release branch \(Strictly done by Team Lead\)

 When the state of the release branch is ready to become a real release, some actions need to be carried out. First, the release branch is merged into `master` \(since every commit on `master` is a new release _by definition_, remember\). Next, that commit on `master` must be tagged for easy future reference to this historical version. Finally, the changes made on the release branch need to be merged back into `develop`, so that future releases also contain these bug fixes.

```text
$ git checkout master && git pull            //Switched to branch 'master'
$ git merge --no-ff release-<version>        //Merge made by recursive.
$ git tag -a release-<version>                       //Replace the <version> with version no.
$ git push origin master
```

 The release is now done, and tagged for future reference.

 To keep the changes made in the release branch, we need to merge those back into `develop`, though. In Git:

```text
$ git checkout develop && git pull      //Switched to branch 'develop'
$ git merge --no-ff release-<version>  
$ git push origin develop
```

This step may well lead to a merge conflict \(probably even, since we have changed the version number\). If so, fix it and commit.

Now we are really done and the release branch may be removed, since we don’t need it anymore:

```text
$ git push --delete origin release-<version>
```

## Hotfix Branches

Hotfix branches are very much like release branches in that they are also meant to prepare for a new production release, albeit unplanned. They arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

The essence is that work of team members \(on the `develop` branch\) can continue, while another person is preparing a quick production fix.

Hotfix branches must follow below rules:

1. Must branch off from `master`
2. Must merge back into `develop` or `master` ;**this must be strictly done by the Team Lead**
3. Branch naming convention: **hotfix-\***

**Creating a hotfix branch \(done by Team Lead\)**

 Hotfix branches are created from the `master` branch. For example, say version 1.2 is the current production release running live and causing troubles due to a severe bug. But changes on `develop` are yet unstable. We may then branch off a hotfix branch and start fixing the problem:

```text
$ git checkout -b hotfix-1.2.1 origin/master  //create a hotfix branch
$ ./bump-version.sh 1.2.1                     //files modified successfully, version bumped to 1.2.1.
$ git commit -a -m "Bumped version number to 1.2.1"    
```

Correct the bug\(s\) and commit changes

#### Finishing a hotfix branch \(done by Team Lead\)

 When finished, the bugfix needs to be merged back into `master`, but also needs to be merged back into `develop`, in order to safeguard that the bugfix is included in the next release as well. This is completely similar to how release branches are finished.

```text
$ git checkout master && git pull        //Switched to branch 'master'
$ git merge --no-ff hotfix-1.2.1
$ git tag -a 1.2.1
$ git push origin master 
```

 Next, include the bugfix in `develop`, too:

```text
$ git checkout develop            //Switched to branch 'develop'
$ git merge --no-ff hotfix-1.2.1
$ git push origin develop
```

The one exception to the rule here is that, **when a release branch currently exists, the hotfix changes need to be merged into that release branch, instead of `develop`**. Back-merging the bugfix into the release branch will eventually result in the bugfix being merged into `develop` too, when the release branch is finished. \(If work in `develop`immediately requires this bugfix and cannot wait for the release branch to be finished, you may safely merge the bugfix into `develop` now already as well.\)

Finally, remove the temporary branch:

```text
$ git branch -d hotfix-1.2.1
```

## References

[A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)

[Push to production three times faster with the right git workflow](https://blog.theodo.fr/2016/09/push-to-production-three-times-faster-with-the-right-git-workflow/)


## 

