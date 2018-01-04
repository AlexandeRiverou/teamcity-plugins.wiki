## Configuration to build from any branch pull request.

Sometimes it is necessary to build using a pullrequest from any branch or a group of branches, the reason can be different for each group, however it is really common to create release branches or hotfix branches that needs to be merge together and test and validate. In this scenarios is quite useful to watch for a pull request in any branch and merge the contents of these two branches to see if the final products of the merge could pass the functional tests.

This page describe the process of configuring the plugin to watch for any branch pull request.

More details about the configuratin of the plugins can be found here:

[Configuring Bitbucket Pull Requests Plugin](https://github.com/ArcBees/teamcity-plugins/wiki/Configuring-Bitbucket-Pull-Requests-Plugin)

1. Configure the PullRequestTrigger the usual way:

Fill the "Username" , "Password" , "Owner" , "Repository" fields, however on purpose leave the "Base Branch" empty

2) with the previous configuration, now the plugin will watch for any pullrequest in the repository, now the only thing missing is to look for a couple of new properties that are available in the build:

* PullRequestTriger.BranchSource
* PullRequestTriger.BranchDestination

These two properties will contains the source and destination branches that were used in the pull request, you can use these two properties and git commands to merge the code during the building time. 

**NOTE:**  Be sure that you are checking out the code in the building agent ("Automatically on agent") and not in the teamcity server, otherwise you cannot access the git commands. more details here ( [Checkout Modes](https://confluence.jetbrains.com/display/TCD9/VCS+Checkout+Mode) )




