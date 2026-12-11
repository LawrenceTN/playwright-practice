Configure your PC 

1. git config --global user.name "Lawrence"
2. git config --global user.email "your-email-or-noreply-address"
3. git config --global credential.helper manager
4. git config --global --list : Checks to make sure those globals were saved
5. Bottom left corner of VScode sign into your GH account
6. git init : inside the PWD to turn current folder into a Git repo (Creates .git [hidden file] folder that holds history of folder) 
7. git commit -m "Initial Setup" : Sets up initially
8. git branch -M main : Names your main branch 'main'  
9. git remote add origin https://github.com/LawrenceTN/my-new-project.git : Sets origin (nickname) to the address of the created repo you made on github.com

How git branches work:

1. 'main' branch is just the default copy
2. Create a branch (copy) from main via "git branch 'name'"
3. Switch to the branch (new copy of main) via "git switch 'name'"
4. Do code changes on this new branch, whatever.
5. Done with changes? 
- git add . (Moves entire pwd to staging area, which is essentially a pre-commit page)
- git commit -m "explanation of code changes" (This is like saving changes made and giving an explanation)
- git push -u origin 'branch-name' (This pushes the current branch (copy of main) to github where then a PR willl be made)
- Go to your github and create a pull request and merge the request.
6. Go back to VS code and switch back to main branch via "git branch main"
7. Notice your changes won't be there despite succesfully merging the new branch with main. Need to do "git pull"
8. You will then see the changes. Delete the old branch via "git branch -d 'name'"

![alt text](image.png)

Commands to run tests:
1. npx playwright test login.spec.ts --project=chromium
This just runs the report and shows a result of passes/fails
2. npx playwright test login.spec.ts --project=chromium --ui
This brings up a UI & allows you to see everyone line of code and the step-by-step changes of the webpage being tested
3. npx playwright test login.spec.ts --project=chromium --headed
Watch the browser in real time. Similar to WDIO.