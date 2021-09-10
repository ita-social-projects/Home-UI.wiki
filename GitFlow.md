## Initial
The default branch is `develop`. All other branches should fork from `develop`.
All merges into `master` should be approved by admin of repo.

## Branches
* feature - name of a branch, for all new integration of functionality
* bug - name of a branch, for all issues which will be found due development / integration
* task - name of a branch(optional), for small adjustments or tech debts
* spike - name of a branch, for all investigations around the project

**NOTE: spike can NOT be merged. This branch is only for investigation. If some changes should be merged, spike should be transformed into feature or task**

## Name convention
* for branches - {type of branch}_{number of user story or bug etc.}/{short description or title}  
_number of user story or bug etc. you could find in each issue near the title_
* for pull-requests:  
  -- title - should contaions title of user story or bug etc. OR short description  
  -- description - should contains description of chnages or list of modification

## Pull Requests
**Before create Pull Request - pull `develop` branch into your curent branch**

When the work under a user story or bug etc. has finished, it should be presented as a pull request with direction into `develop` branch.  
Pull request into `develop` branch can be merged only after TWO approves.  
Pull request into `master` branch can be merged only after TWO approves and approved by the admin of repo.

**All branches after merge into `develop` should be deleted**

