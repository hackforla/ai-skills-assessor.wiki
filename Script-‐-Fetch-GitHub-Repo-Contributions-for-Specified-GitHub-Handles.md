# Script - Fetch GitHub Repo Contributions for Specified GitHub Handles

This script captures all issues and pull requests that a specific list of users are involved with in a given repository. The data can then be used to run label attachment and resume-bullet generation prompts with an LLM.

## Status
Proof of Concept

### Files

- ai-skills-assessor/.github/workflows/poc_repo_fetcher.yml
- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_repo_fetcher.py
- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_target_repo.json

Note: The following folders/files were created initially but are no longer used and can be ignored:
- ai-skills-assessor/issue_contributor_fetcher/org_fetcher
- ai-skills-assessor/.github/workflows/_org_fetcher.txt 

#### File details

- ai-skills-assessor/.github/workflows/poc_repo_fetcher.yml:
  - This GitHub Actions workflow installs dependencies, checks for a GitHub token, and runs the Python script to fetch issue and PR contributions. It is triggered manually from the Actions tab and uploads the results as a CSV artifact.

- ai-skills-assessor/issue_contributor_fetcher/poc_repo_fetcher/poc_repo_fetcher.py:
  - This Python script uses the GitHub REST API to fetch issues and PR contributions for the users specified in the JSON config. If no users are provided, it fetches all issues and PRs for the specified repository.

- poc_target_repo.json:
  - This JSON file provides input for the script with the following fields:
    - repo (required): "repo-owner/repo-name"
    - users (optional): a list of GitHub usernames to filter by

  - Example format:
`{
   "repo": repo-owner/repo-name,
   "users": ["User1", "User2"]
}`

  - Behavior:
    - If users is empty or omitted → fetches all issues and PRs for the repo.
    - If users are specified → fetches issues and PRs contributed by those users.

