# tse-awesome-tool
Welcome to the awesome-tool wiki! This guide will show how to onboard new TSE Repositories with our monday.com tool.

# HOWTO

## Prerequisites
- Assume that all branches will be formatted as: `<feature/staging/hotfix/...>/[username]/[description]` where `[description] = [Monday Item Id]-three-to-four-word-phrase`. ex. `feature/dmhacker/845571105-deploy-tool`
- Assume that GitHub Teams under TritonSE are created.
- Assume that GitHub repos for each project are created.
- Assume that monday.com boards are set up for every team.
- Assume that Slack channels are set up for every team.

## Components
We will need to create CODEOWNERS, Pull Request template, set up Branch Protection, set up Slack Integration, and teach Developers how to fill out PRs.

## CODEOWNERS
[CODEOWNERS DOCUMENTATION](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/about-code-owners)

Steps:
1. Create a .github folder in root
2. In ~/.github/, create a file named CODEOWNERS
3. Inside CODEOWNERS, include the following lines and customize the text in curly braces.
```
# This requests a review from the PM
* @{PM username}

# This requests a review from the team
* @TritonSE/{team name}
```

## Pull Request Template
[PULL REQUEST TEMPLATE DOCUMENTATION](https://docs.github.com/en/free-pro-team@latest/github/building-a-strong-community/creating-a-pull-request-template-for-your-repository)

Steps:
1. Create a .github folder in root if it is not there already
2. In ~/.github/, create a file named pull_request_template.md
3. Inside pull_request_template.md, include the following lines and customize the text in curly braces.

```
### Administrative Info
Monday Board ID: {Board ID here}
Make sure your branch name conforms to: `<feature/staging/hotfix/...>/[username]/[Monday Item ID]-[3-4 word description separated by dashes]`. Otherwise, please rename your branch and create a new PR.

### Changes
What changes did you make?
- TODO

### Testing
How did you confirm your changes worked? 
- TODO

### Confirmation of Change 
Upload a screenshot, if possible. Otherwise, please provide instructions on how to see the change.

| [TODO Screenshot Title] |
| --- |
| [TODO Screenshot Link] |
```
4. For the Monday Board ID field, paste your project’s board ID from monday.com. You can find this in the url when on your board’s page. It should be after the “boards/”. For example, the Monday Board ID for awesome-tool is `785685546` from `https://triton-software-engineering.monday.com/boards/785685546/`

## Branch Protection
There are a few protection rules to set up on each team’s repository. 

Steps:
1. Create a PR with literally anything on your desired repository. 
2. example: “Update README”
3. We need this so that Branch Protection picks up the status check for the repository.
4. Navigate to Settings -> Branches.
5. To the right of Branch protection rules, click the “Add rule” button.
6. We are only interested in protecting the main/master branch.
7. Set the branch name pattern to main or master, whichever one is the default branch.
8. Select “Require pull request reviews before merging” to checked. 
9. Set “Required approving reviews” to 2. We will require the PM and another team member to approve PRs.
10. Select “Require review from Code Owners” to checked.
11. Select “Require status checks to pass before merging” to checked.
12. Select “Require branches to be up to date before merging” to checked.
13. Select the “Awesome Tool” as a required status check.
14. Select “Include administrators” to checked.
15. At the end, your Branch protection rule should look like this (tests is not required, that is CICD from Github Actions set up for the awesome-tool repo):

TODO
