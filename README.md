# comp30780_group2 

## Where to Find Things
- **Task Checklist:** https://docs.google.com/spreadsheets/d/1-QJwxGXTGF0Baz0Dyf3BR-lWxEtI_Vfsv9we4skea_c/edit?usp=sharing

A Google Sheet task list with several sheets used for tracking our progress and communicating our progress with each other in terms of the project coding itself, the status updates and proposals and agenda emails to the demonstrator


## 📁 Project Directory

```text
comp30780_group2/
│   # Practice notebooks for exploring data sources
├── 000_practice/                         
│   ├── fbref_practice.ipynb
│   ├── geonames_practice.ipynb
│   └── meteostat_practice.ipynb
│
│   # All data-related folders
├── 100_data/                             
│   ├── 110_scraping/
│   ├── 120_datasets/
│   │   ├── raw/
│   │   └── cleaned/
│   └── 130_cleaning/ # Scripts or notebooks for cleaning data 
│                    
│   # Main analysis notebooks by research question
├── 200_analysis/                         
│   ├── 200_data_exploration/
│   │   └── 01_heat_index_analysis.ipynb  # Weather-related heat index analysis
│   ├── 210_rq1_technical/
│   │   ├── 201_binning_data/                 # Cleaning steps for RQ1 datasets
│   │   └── ../200_data_exploration/202_binned_data/             # Binning logic for technical variables
│   ├── 220_rq2_discipline/
│   └── 230_rq3_men_vs_women/
│
│   # Output Graphs
├── 300_results/                          
│   ├── 310_rq1_technical/
│   ├── 320_rq2_discipline/
│   └── 330_rq3_men_vs_women/
│
└── README.md

```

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
