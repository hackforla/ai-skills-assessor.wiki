### Bonnie in issue #4 said she wanted this wiki page to temporarily store data relevant to this project.

# AISA info clipboard

> [!NOTE]
> Add to wiki

### Resources
- [Labels List](https://docs.google.com/spreadsheets/d/1Vhb-7IbRiM6xkaCykTzvOEO83XRRfe2pnZ4MQfKcCrc/edit?gid=2090229714#gid=2090229714)
- GHA help
   - [Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)
   - [HfLA's GitHub Actions Guide](https://github.com/hackforla/website/issues/6537#issuecomment-2041147335)
   - [GitHub Actions Documentation](https://docs.github.com/en/actions)
   - [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
   - [GitHub API](https://docs.github.com/en/rest?apiVersion=2022-11-28)
   - [GraphQL Explorer](https://docs.github.com/en/graphql/overview/explorer)


Sort the following into relevant info to be added to the wiki.  Also, Will didn't know this when he wrote it, but the script will get reused because we will likely revise and add labels, and possibly even delete labels.


> Note from WG/ Website: I was mistaken in thinking that we had code to **add** labels to the repo- we do not. The code I was thinking of is for copying existing labels from one branch to another branch. 
> 
> If this script only needs to be a one-time utility, it probably makes sense to run this from the command line. For example, in VSCode as a Python script then looping through the CSV or JSON (or equiv in JavaScript). I tested this in my repo:
>   ```  
>   import subprocess
> 
>   owner = "hackforla"
>   repo = "ai-skills-assessor"
>   
>   label_name = "Test Label"
>   label_desc = "Label created for testing"
>   
>   
>   command = [
>       "gh", "api", "--method", "POST",
>       f"/repos/{owner}/{repo}/labels",
>       "-f", f"name={label_name}",
>       "-f", f"description={label_desc}"
>   ]
>   
>   try:
>       result = subprocess.run(command, check=True, capture_output=True, text=True)
>       print("Label created successfully:")
>       print(result.stdout)
>   except subprocess.CalledProcessError as e:
>       print("An error occurred while creating the label:")
>       print(e.stderr)
>   ```  
> 
> Otherwise, this can be written as a GitHub Action similar to what we are doing with the GHAs in Website. The [HfLA's GitHub Actions Guide](https://github.com/hackforla/website/issues/6537#issuecomment-2041147335) explains what we typically do, and [issue-trigger.yml](https://github.com/hackforla/website/blob/gh-pages/.github/workflows/issue-trigger.yml) is a good example of a YML, and [get-team-members.js](https://github.com/hackforla/website/blob/gh-pages/github-actions/utils/get-team-members.js) of a JS. 
> 
> 


### Project Team / Skills

- Andrew Taylor
   - GitHub: chinaexpert1
   - LinkedIn: 
   - Project Title:
   - Skill detail: Programs in Python with no JavaScript experience. Looking for pair programming.
- Bonnie Wolfe
   - GitHub: experiementsinhonesty
   - LinkedIn: 
   - Project Title: Product Manager 
   - Skill detail: some JavaScript programming
- Sandy Wang 
   - GitHub: sandy3w
   - LinkedIn: 
   - Project Title: 
   - Skill detail: 


#### List of GitHub handles for the sample/test runs

- JackRichman
- JasonUranta
- mgodoy2023
- Zak234
- anonymousanemone

### Repo to check their issues
https://github.com/hackforla/website


The overview of the project is that we will be 
- Using the GitHub issue API, do a RESTful request of "involved:username" triggered by time (periodic), to gather issues by user,
- Pass that big block of raw text to an LLM over an API to distill: authorship, role, and contribution
   - Take the block of text by issue by user from Github issue API and create resume ready bullets so users can contribute on an issue by issue basis and know what skills they are acquiring.-    
   - Compare to the Skills labels from our Internship dashboard, and provide a list of skills that apply for that user on that issues' history.