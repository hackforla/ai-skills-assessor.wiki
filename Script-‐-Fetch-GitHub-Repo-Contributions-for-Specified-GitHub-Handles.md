# Script - Fetch GitHub Repo Contributions for Specified GitHub Handles

We need to write a script to capture all the issues and PRs that a specfic list of people are involved with on a specific repo, so that we can run the label attaching and resume bullet writing LLM prompts against those issues.

## Status
Proof of Concept

### Files

- ai-skills-assessor/.github/workflows/poc_repo_fetcher.yml
- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_repo_fetcher.py
- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_target_repo.json

The following folders and files were created with intentions of being added the issue but is now no longer used, thus they can be ignored:
- ai-skills-assessor/issue_contributor_fetcher/org_fetcher
- ai-skills-assessor/.github/workflows/_org_fetcher.txt 

#### File details

- ai-skills-assessor/.github/workflows/poc_repo_fetcher.yml:
  - This GitHub Actions workflow installs all required dependencies, checks for a GitHub token, and runs the Python script to fetch issue and pull request contributions. It's triggered manually from the Actions tab and uploads the results as a CSV artifact.

- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_repo_fetcher.py:
  - This script uses the GitHub REST API to fetch all issues and contributions specified users have made to specified repos (where both parameters are set in the json file). If no users are inputted, the script will return all issues and PR for the specifed repo.

- issue_comments.json:
  - This file stores the input needed for the Python script. It includes two fields, repo and users (optional), which is then read by the Python script to either:
1. Return all issues and PR for the specified repo (if users is not specified).
2. Return all issues and PR contributions for the specified repo and user (when users is specified).

The file must be formatted as following:
`{
  "repo": ""repo-owner"/"repo-name",
  "users": ["User1", "User2"]
}`