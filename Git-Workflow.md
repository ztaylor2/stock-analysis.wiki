Git Workflow:

- Use GitHub issues for todos
- Production branch for testing (develop branch in image below represents this)
- Master for production deployment
- Not pictured: backup production branch.  

Git Workflow
=============

## General branch structure
* Master branch
* Production branch
  * Only branch that will push to master
* Backup production branch
* Feature branches
  * Only pushing and pulling from production branch

## Starting a new feature
* Start from an up-to-date _production_ branch   
  * `git checkout production`  
  * `git pull origin production`
  *  Create a new feature branch with `git checkout -b <branchname>`  
* Do work on your feature branch and **add**, **commit**, and **push**   
  * `git add <file>`  
  * `git commit -m <useful message>`   
  * `git push origin <feature_branch_name>`
* On GitHub...
  * Create a Pull Request (PR) for that branch on GitHub
  * Have someone else review the code in the PR and merge it to production


## Time to Merge

**WHEN A PULL REQUEST FROM SOMEONE ELSE'S \<FEATURE BRANCH> IS MERGED TO PRODUCTION, EVERYONE MUST DO THESE STEPS**  

 * commit changes to your _feature branch_
   * `git add <file>`  
   * `git commit -m <useful message>`   
 * update your local _production_ branch  
   * `git checkout production`   
   * `git pull origin production`  
 * update your _feature branch_ with changes in _production_  
 	 * `git checkout <feature_branch_name>`  
   * `git merge production`   
 * handle merge conflicts _if there are any_  
  	* Check all of your project files for the markers that indicate merge conflicts (in other words, the `>>>>>>>>>` and `HEAD` stuff that has mysteriously appeared in your code)
  	  * Edit the code to remove the redundancies causing the merge conflict, and eliminate the markers
  	  * `git add <affected-files>`
  	  * `git commit -m "merged production"`  