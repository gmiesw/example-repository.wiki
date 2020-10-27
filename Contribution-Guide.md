For contributing source code to the project smoothly, every contributor should follow the below guidance.

![alt text](https://raw.githubusercontent.com/wiki/microsoft/nni/images/branches.png)

### Branch
- Release candidate branch
Use master branch as release candidate branch, only feature/bug fix which fully passed test can commit to this branch.

### Stabilizing branch
- For each release version, the release manager will create a corresponding branch and start integrate test on that branch. Only bug fix pull request is acceptable for this branch. The release manager is also responsible for regularly merge back the issue fixing commits back to the release candidate branch.

### Stabilized branch
- For each released version, keep the corresponding branch. Usually they won't be updated again, except for critical problems.

### Developing branch
- For feature developing or bug fixing, should create specific branch by contributors themselves name as dev_feature name or dev_issue id, and complete and fully pass test before submit pull request.