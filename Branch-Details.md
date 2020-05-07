### Branches

All branches in this repo
* Master
* Deploy

## Master:

This is for development every small change will be updated in master branch.

## Deploy:

* This branch is a replica of live code. Once the feature is ready it will be merged into this branch. GitHub Actions are integrated into this branch. 
* When we merge the feature it will trigger the GitHub Action (deploy.yml). Which push the code into the kube-yaml-gen.github.com repo in the kube-yaml-gen organization.
