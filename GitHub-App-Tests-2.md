Conclusion: Creating a Git Hub team with the privileges to maintain and add this to the Bypass List is the best option for solve conflicts from git hub. 

Resolve conflict within GitHub page. 
GitHub lets us resolve the conflicts on the same page. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/12f0a6a4-3212-441e-8b81-dd0c4fdbfc47)

The problem in our case is we have some protected branches and the merge option is disable. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/a40c75f4-6b6f-4472-a8bf-3423b0bfe123)

For this test we have created a organization, a repo and did some Pull Request to have conflicts there. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/a97c3c29-1a8e-40fb-8dae-b8babcc41718)


What about Rulesets ? Some configs apply to a set of branches, maybe with a pattern (release/, main...), with a specific name or even all the branches. One rule is about "Restrict updates" and this don't allow to update the branch if it has conflicts. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/2dcacd54-d7ce-4fa7-ada9-712fa4d78d78)

In the next example, we will add one team to Bypass list in this specific ruleset. We have created this team from "Collaboratos and teams" option, specifically with the people allowed to fix these conflicts with the "Maintain" role. We can see that the accounts allowed could resolve conflict while another no. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/b52278bb-4a52-446d-b894-4e7d37d240c9)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/d3add0ba-95a0-4c27-b4ce-9bf3a63df7fe)


Pull request review from profile in the team.

![image](https://github.com/juandiego1152/TestApps/assets/28796562/8575b0c0-ae79-4a02-94bd-3233ccce0ed6)

Pull request review from profile NOT in the team.

![image](https://github.com/juandiego1152/TestApps/assets/28796562/86d04b02-fd00-4ba9-8c26-025507d8d4f2)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/4110caea-227e-4fd7-ae53-bd6ab1e6346b)


Also, we tried to do a force push Not having and having permission to do the update. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/507c406a-6a75-4568-a421-f3906351b96e)

## GitKraken 
Could be a nice tool to download and facilitate the use of Git Hub and the resolution of conflicts. 
Git Terminal with live Git Visualizations: Commit Graph, Diff, Blame & History. Built-in Merge Conflict Editor. Dark/Light Themes. Integrations. Download Free! Predicts Merge Conflicts. Interactive Rebase. Git Hosting Integrations.

https://www.gitkraken.com/lp/e3?utm_feeditemid=&utm_device=c&utm_term=git%20desktop%20tools&utm_campaign=GK+Git+GUI+-+Search+(EN)&utm_source=google&utm_medium=ppc&hsa_acc=1130375851&hsa_cam=18519961346&hsa_grp=145767943327&hsa_ad=626305507890&hsa_src=g&hsa_tgt=kwd-1714700189439&hsa_kw=git%20desktop%20tools&hsa_mt=b&hsa_net=adwords&hsa_ver=3&gad_source=1&gclid=Cj0KCQiAzoeuBhDqARIsAMdH14H3wFToZPS6y4zSayTbje3RB3HUyQDuKNGPYMfjPh831TmVt02qWtsaAqtXEALw_wcB


## Mergify
Allow us to see all the pull requests" and it gives us some tools to merge the Pr. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/b587513b-12ad-4268-8df3-473360de676f)

Update option, update the branch with the origin branch and create a new Pull Request

![image](https://github.com/juandiego1152/TestApps/assets/28796562/55d48f7f-98ef-4206-8f62-26acbe9ba4ec)

![image](https://github.com/juandiego1152/TestApps/assets/28796562/dc327f0f-3c6c-4e67-8a87-bb147f2e397e)

Mergify has a "Merge Queues" https://docs.mergify.com/merge-queue/  A merge queue is a mechanism to manage and control the order of merging pull requests into the main branch of your repository. It helps streamline the development process, reduce merge conflicts, and maintain a healthy and stable codebase.

![image](https://github.com/juandiego1152/TestApps/assets/28796562/41e8609d-26da-4335-8734-1684923163ec)

However, it is not a useful tool since to create the Pull Request for the queue is necessary to run every PR with the specific rules that want to apply in the PR. In this case, we took the initial rules of the documentation after we created the new PR. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/c2b6cf54-b8f0-4dd4-b81b-05aad3fd358c)


## meercode
The main page isn't working after install the app from marketplace: https://api.meercode.io/api/github/callback?code=0641a68a825ec3978926&state=login
![image](https://github.com/juandiego1152/TestApps/assets/28796562/aba988ff-f838-4c81-98fc-98bf34fc64f3)

## dpulls https://www.dpulls.com/docs#/quickstart
It's not a functional app for us since it is necessary to write a comment in the pull request with the number of PR that it depends on. 

![image](https://github.com/juandiego1152/TestApps/assets/28796562/5321a91c-33cb-4b2b-9b5e-2d37bb2b58d8)
![image](https://github.com/juandiego1152/TestApps/assets/28796562/854ea71e-10f0-41df-8c6c-8d6530adcfd0)

Here we can read more about the pull request dependencies: https://www.dpulls.com/docs#/dependencies






