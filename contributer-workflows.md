Contributer workflows

Depending of your profile and permissions you can contribute using one of these workflows ([pdf](src/Workflow-for-contributions.pdf), [pptx](src/Workflow-for-contributions.pptx)):
* Eclipse official commiter
* GEMOC Initiative member
* Other contributer

For most case, think to also look into the [command memos](Home) that helps to follow these workflows.

## Eclipse official commiter
![Slide Eclipse official commiter workflow](img/slide_official_commiter_workflow.png)


* http://github.com/eclipse/gemoc-studio`*`
	* http://github.com/eclipse/gemoc-studio
	* http://github.com/eclipse/gemoc-studio-modeldebugging
* http://ci.eclipse.org/gemoc and most specifically the multibranch pipeline: https://ci.eclipse.org/gemoc/job/gemoc-studio/ 

## GEMOC Initiative member
![Slide GEMOC INS member workflow](img/slide_gemoc_ins_workflow.png)

* http://github.com/gemoc
	* http://github.com/gemoc/gemoc-studio-jenkins
	* http://github.com/gemoc/gemoc-studio-jenkinsfork
	* http://github.com/gemoc/gemoc-studio-modeldebugging-jenkinsfork
* http://ci.inria.org/gemoc

* Add a branch for your development in gemoc-studio-jenkins in order to get CI support
	* All repositories with the same branch name will be used simultaneously in order to build your variant of the studio.
	* Edit the jenkinsfile to use more repositories
* When creating the Pull Request
	* In the comment: Add a link to the CI job that successfully build your contribution (without test regression)


## Other contributer
![Slide GEMOC INS member workflow](img/slide_other_contribution_workflow.png)

* Make sure to be up-to-date with the master, make sure to regularly synchronize the masters (for each repositories)
* if possible compile a full studio in order to launch the tests. (see https://github.com/eclipse/gemoc-studio/tree/master/dev_support/full_compilation for compilation instructions)