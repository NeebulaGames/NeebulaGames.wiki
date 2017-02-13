These are the guidelines that all the members must follow when using Git in shared repos. Some exceptions may apply in, for example, asset repositories where branching schemes, etc. are difficult to follow or involve more work than it should.

## Repository structure
All the repositories must follow a Git flow structure, so all repositories must contain a *master* branch and a *develop* branch.

### Branch naming conventions
These are the naming scheme for the different branches in the repo:
- **master**: Contains stable snapshots of the project. Only fully tested code and correct assets should be included in this branch. Only the lead developer can make merges to this branch.
- **development**: Contains the current development state of the project. This branch should *always* contain a working copy of the project, that means that only that functionality that works and doesn't break the build can be included. This branch shouldn't receive direct commits, only merges from pull requests reviewed and tested by a member of the team.
- **feature/_NameOfTheFeature_**: All the functionalities should be developed using a separate branch using this name scheme. The name must be short and descriptive, and it can include the #number of the issue related at the beginning (optional).
- **hotfix/_NameOfTheFix_**: All the hotfixes of the master branch should be developed in those branches. Once the hotfix is finished and integrated into master, it should also be integrated in the development branch if necessary.
- **release/_ReleaseName_**: Once the development has finished, the development branch should be forked in a release branch where it will be stabilized, that means that only bugfixes can be developed in release branches. Each bug fixed may be merged in the development branch too. Once the branch is stabilized it can be merged in master and in development if necessary.

### Merging
Branches can't be merged directly, instead the developer has to create a **Pull Request** which should be approved by another team member. Pull requests can have team members assigned if necessary, but by default, everyone can review and merge them.

### Pull requests
**No more than 3 pull requests** (PR) should be active at the same time. If this happens, arrange a review with another developer in order to accept or deny the review.

If the PR should reference or close an issue, specify it in the description when opening the PR. The description of the PR should be copied in the merge commit in order to keep necessary information and/or the referenced issues.

## Commits
All commits must be in imperative form and will be limited to 72 characters. If a longer message is needed, use the following lines (the _description_ field) of the commit to add more information, but always keep the commit under the character limit.

### Referencing issues
When a commit is related to an issue it should reference it in the second line of the commit.

If a commit is related to an issue it may include a **references #_issueNumber_** in the second line or **closes #_issueNumber_** if the commit closes an issue.

There are two main scenarios in which the issue should be specified or not:

#### The issue is being developed inside a branch
When a issue is being developed under a branch, commits don't have to include a reference to the issue they are related. Instead, the issue must be referenced or closed in the merge commit of the **Pull Request**.

#### The issue is being developed directly on *develop*
If the issue is being developed directly on develop, the commits must contain a reference to the issue they are related and close the issue when finished.

