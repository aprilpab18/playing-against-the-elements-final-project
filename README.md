# comp30780_group2 

## Where to Find Things
- **Task Checklist:** https://docs.google.com/spreadsheets/d/1-QJwxGXTGF0Baz0Dyf3BR-lWxEtI_Vfsv9we4skea_c/edit?usp=sharing

A Google Sheet task list with several sheets used for tracking our progress and communicating our progress with each other in terms of the project coding itself, the status updates and proposals and agenda emails to the demonstrator

- **Project Directory:** comp30780_group2

## Git Ground Rules
    1. Communicate with each other before making big update decisions
    2. `git pull` in GitBash before starting on own tasks
    3. Before `git push` please let others know to avoid clashing
    4. If you're unsure of anything git-related, don't be shy to ask! :)
    5. Try to use GitBash for any git control

## Getting started
These are the Go-To Git Commands (in order) of how to get started when working on our project
1. `cd comp30780_group2`: Go into our project folder first in terminal to get started

2. `git pull`: Updates your local repo with the main repo to ensure everyone's code is up to date with others' code

3. Start working on code in your Jupyter Notebook/Jupyter Lab as normal inside the comp30780_group2 folder

4. `git add .`: When finished your tasks, tell git to add all files you've just worked on to your commit to the main repo

5. `git commit -m "(insert message)"`: Adds a message or title to your commit. Ensure to name it wisely.

4. `git push`: Pushes your commits to the main repo for others to pull to see and work with.

## Forgot to `git pull` and need to push?
1. `git status`: Check your work so far

2. `git add .`: Add your changes
   `git commit -m "(insert message)"`: And commit

3. `git pull --rebase`: Rebase your changes on top of the latest `main`.
This reapplies your changes on top of what's already there. 

4. `git push`

## Adding folders
1. `cd (insert path address)`: Navigate to where you want to add the folder

2. `mkdir (insert name)`: Making the folder

3. `touch (folder name)/.gitkeep`: Optional! If you want to push an **empty** folder, to make it appear in git for everyone to see you need to add a `.gitkeep` which is just normal practice to put something in an empty folder. If unsure just text me (April). 

4. `ls`: Verify that it worked

5. Continue with steps from Go-To Git Commands

## Want To Use a Branch?
1. `git checkout -b (insert name)`: Creates a new branch and switches you to it

2. `git push -u origin (insert name)`: Pushes branch to GitLab

3. Start working on code in your Jupyter Notebook/Jupyter Lab as normal inside the comp30780_group2 folder

4. Do the usual `git add .`, `git commit -m ""` & `git push` to push your changes to **your branch**.

5. (Recommended): Go to GitLab to create a **New Merge Request** and follow instructions there.

6. `git checkout main`: Go back to the original `main` branch in your terminal

7. `git branch -d (insert name)`: Delete your branch locally


## Other Usefull Commands
- `ls`: Shows all files
- `cd foldername`: Changes into a folder
- `pwd`: Shows your current path (where you are)
- `jupyter notebook`: Launches the notebook interface (if Jupyter is installed)

### Use `git status` to check what’s going on
It tells you what files are modified, staged, or untracked. 

### Keep Commit Messages Short but Clear
Use action-based messages like:
- Add new notebook for data cleaning
- Fix bug in analysis script
- Update README with Git tips

### Avoid working on the same file as someone else
Especially for notebooks — it's hard to merge them. Coordinate with teammates to avoid overlap.

### Ask before resolving conflicts
If Git shows a conflict (usually in notebooks), talk to your teammate before choosing what to keep.

### Add your files

- [ ] [Create](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#create-a-file) or [upload](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#upload-a-file) files
- [ ] [Add files using the command line](https://docs.gitlab.com/ee/gitlab-basics/add-file.html#add-a-file-using-the-command-line) or push an existing Git repository with the following command:

```
cd existing_repo
git remote add origin https://csgitlab.ucd.ie/aprilpab18/comp30780_group2.git
git branch -M main
git push -uf origin main
```


### Collaborate with your team

- [ ] [Invite team members and collaborators](https://docs.gitlab.com/ee/user/project/members/)
- [ ] [Create a new merge request](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html)
- [ ] [Automatically close issues from merge requests](https://docs.gitlab.com/ee/user/project/issues/managing_issues.html#closing-issues-automatically)
- [ ] [Enable merge request approvals](https://docs.gitlab.com/ee/user/project/merge_requests/approvals/)
- [ ] [Set auto-merge](https://docs.gitlab.com/ee/user/project/merge_requests/merge_when_pipeline_succeeds.html)

### Test and Deploy

Use the built-in continuous integration in GitLab.

- [ ] [Get started with GitLab CI/CD](https://docs.gitlab.com/ee/ci/quick_start/index.html)
- [ ] [Analyze your code for known vulnerabilities with Static Application Security Testing(SAST)](https://docs.gitlab.com/ee/user/application_security/sast/)
- [ ] [Deploy to Kubernetes, Amazon EC2, or Amazon ECS using Auto Deploy](https://docs.gitlab.com/ee/topics/autodevops/requirements.html)
- [ ] [Use pull-based deployments for improved Kubernetes management](https://docs.gitlab.com/ee/user/clusters/agent/)
- [ ] [Set up protected environments](https://docs.gitlab.com/ee/ci/environments/protected_environments.html)

***


### Support
Tell people where they can go to for help (WhatsApp or Email).

### Contributing
State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood that the changes inadvertently break something. Having instructions for running tests is especially helpful if it requires external setup, such as starting a Selenium server for testing in a browser.
