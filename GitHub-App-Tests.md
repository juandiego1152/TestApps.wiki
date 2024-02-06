1. https://github.blog/changelog/2022-08-18-bypass-branch-protections-with-a-new-permission/
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/managing-custom-repository-roles-for-an-organization#repository
1. https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
1. https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/about-custom-repository-roles
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-peoples-access-to-your-organization-with-roles/managing-moderators-in-your-organization
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-peoples-access-to-your-organization-with-roles/maintaining-ownership-continuity-for-your-organization
1. https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/managing-custom-repository-roles-for-an-organization
1. https://www.youtube.com/results?search_query=custom+roles+git+hub
1. https://www.youtube.com/watch?v=3zSj_Q02yLU
1. https://www.youtube.com/watch?v=Gaffi-KFCUA
1. https://www.youtube.com/watch?v=kKbIEPsLj88
1. https://docs.gitlab.com/ee/user/project/protected_branches.html






Resolve conflict within GitHub page. 
GitHub lets us resolve the conflicts on the same page. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/12f0a6a4-3212-441e-8b81-dd0c4fdbfc47)

The problem in our case is we have some protected branches and the merge option is disable. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/a40c75f4-6b6f-4472-a8bf-3423b0bfe123)

For this test we have created a repo and did some Pull Request to have conflicts there. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/96f03c4e-dfa4-403c-8b82-e756b156f12c)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/b5a815fb-00d2-4e65-9853-a82de9e723bc)

What about the: Branch protection rules ? Some configs apply to the specific branch that we put there. One rule is about Allowing force pushes, this allows specific people to force a push. 
![image](https://github.com/juandiego1152/TestApps/assets/28796562/ccc79d2f-73d7-4766-a7cb-79e95aaf1ecb)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/aae507db-df21-4c97-aa63-e78f05f103d9)


Also, we have a ruleset, which lets us apply some config rules to a set of branches, maybe with a pattern (release/, main...), with a specific name or even all the branches. The problem with the ruleset in our case covering conflicts is if we "Block force pushes" (picture 2 below) we don't have the option to put specific people there but the option "Branch protection rules" will still working. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/089801d1-e2a2-41b2-9e6d-db84e64532df)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/01ac68e9-2a5c-4d4a-b18c-3e4f021823fe)

In the next example, we're going to allow one account to force pushes, but we're not going to block force pushes from the rulesets. We can see that the account allowed could resolve conflict while another no. 

Account allowed: 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/b9262231-de4e-479b-9896-c1c7f59cb72e)

Pull request review from profile allowed.

![image](https://github.com/juandiego1152/TestApps/assets/28796562/8575b0c0-ae79-4a02-94bd-3233ccce0ed6)

Pull request review from profile NOT allowed.

![image](https://github.com/juandiego1152/TestApps/assets/28796562/4110caea-227e-4fd7-ae53-bd6ab1e6346b)


![image](https://github.com/juandiego1152/TestApps/assets/28796562/76363373-403e-4515-8e63-730a6a2a4072)

















## Mergify
let us see "All pull requests" and also "My pull request" 
![image](https://github.com/juandiego1152/TestApps/assets/28796562/b587513b-12ad-4268-8df3-473360de676f)

And it give us some tools go merge the Pr. 
![image](https://github.com/juandiego1152/TestApps/assets/28796562/6c7c5124-50c9-4cc1-b627-d065e9fd44e6)

Update option, update the branch with the origin branch and create a new Pull Request
![image](https://github.com/juandiego1152/TestApps/assets/28796562/55d48f7f-98ef-4206-8f62-26acbe9ba4ec)
![image](https://github.com/juandiego1152/TestApps/assets/28796562/dc327f0f-3c6c-4e67-8a87-bb147f2e397e)


## meercode
The main page isn't working after install the app from marketplace: https://api.meercode.io/api/github/callback?code=0641a68a825ec3978926&state=login
![image](https://github.com/juandiego1152/TestApps/assets/28796562/aba988ff-f838-4c81-98fc-98bf34fc64f3)

## dpulls https://www.dpulls.com/docs#/quickstart
It's not a functional app for us since it is necessary to write a comment in the pull request with the number of PR that it depends on. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/5321a91c-33cb-4b2b-9b5e-2d37bb2b58d8)
![image](https://github.com/juandiego1152/TestApps/assets/28796562/854ea71e-10f0-41df-8c6c-8d6530adcfd0)

Here we can read more about the pull request dependencies: https://www.dpulls.com/docs#/dependencies






