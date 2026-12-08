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