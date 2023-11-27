## Branches
All commits should be promoted in the following order:
`master => master-stable => prod-beta => prod-stable`

It means, ideally, a commit should never be pushed directly to `prod-stable` without being pushed to its predecessor branches before.

## Status of branches
As much as possible we should try to keep the flow of commits across branches. Eventually all commits from `master` will arrive to the `prod-stable` branch.

We can see the status of all branches and its correspondent commits using a helper tool like https://carlosthe19916.github.io/gh-branches-dashboard/monitor/RedHatInsights/dbaas-ui/branches but we can also use any other tool of our preference.

## Promote changes
- Move your terminal to the branch from which you are going to cherry-pick a commit from. E.g.
`git checkout master`
- Identify the commit you want to cherry-pick. You can use the following command to see your commit:
`git log`
- Move your terminal to the branch you want to move the commit to. E.g.
`git checkout master-stable`
- Create a temporary copy of the branch
`git checkout -b my_cherry_pick`
- Cherry pick the desired commit
`git cherry-pick COMMIT_ID`
