We are using the git-flow branching model

We do not have out app in the production, so there is no need for such strict branching model. However, I believe it is good to try it out.

## Branches
1. `main` - Main branch
2. `develop` - Develop branch
3. `dev-***` - For any feature, bug, experiment, etc.
4. `hotfix-***` - For fixing main
5. `release-***` - To get develop to the main

## Mindset
1. You never commit to main
2. Found a bug on `main` => Make a `hotfix-***`, fix, pull request, update `develop`
3. Small change on `develop` => Commit to it directly
4. Big change on `develop` => Make a `dev-***`, work + sometimes update from `develop`, pull request
5. To bring changes from `develop` to `main`, do it through a new `release` branch

Exceptions are allowed