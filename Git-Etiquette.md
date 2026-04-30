

### Branching 
Before working on a ticket, first create a branch. You can do this in either GitHub Desktop or in Visual Studio Code itself.
- In GitHub desktop, select the "Current Branch" button at the top of the screen, then select new branch.
- In Visual Studio Code, you can create a new branch by clicking your current branch button at the bottom left.

Remember to always branch off from main, and not any other branch you've worked on.

When Creating a branch it should be named as one of the three options:
- feature/feature-name-issueNumber
- fix/fix-desc-issueNumber
- chore/chore-name-issueNumber. 

DO NOT use uppercase letters when branching, and please use the full 'feature' rather than just 'feat'; this could cause issues later on for us!

This is to make sure branches are easily identifiable to the corresponding ticket. Usually, you would use feat/ as you would typically be adding new features to the codebase. 

<img width="2370" height="557" alt="image" src="https://github.com/user-attachments/assets/9b5501bc-0727-4f62-b17c-04f8b628ba67" />



### Commits
Once you've made some progress, you should always commit even if you aren't finished. This is good practice as it is makes it easier for someone who's seeing your PR; it helps them understand what steps you took if you commit often. This does not mean committing after every line though.

When committing to your branch, you must have the content of the commit to be either:
- feat: short description of what you've done in this commit
- fix: short description of what you've fixed in this commit
- chore: short description of the chore you've done in this commit

Commits can be done by typing commands in the terminal or through Visual Studio Code features.
- In the terminal, you can type the following commands:
    - git status
    - git add . (to add all files, or manually do git add file/directory/you/want/to/add.tsx for each file you want to add for this commit)
    - git commit -m "commit content mentioned above (feat: OR fix: OR chore: )
    - git push
- On Visual Studio Code, you can navigate to the Source Control page (the third button from the left navigation bar) to commit:
    - You can just leave the changed files as is if you're committing all your changes
    - If you want to commit only some files, hover over those files in the changed list below and click the '+' button to stage changes
    - Write the commit content in the message bar above in the required format
    - Click the commit button once done, and click the sync changes button again to push

When you have finished your task/feature completely and pushed everything, you then have to open up a pull request for review (this includes after testing your features!)

### Pull Requests (PR)
Once you push your final changes, if you go to the Rapture repository in GitHub you'll see a new popup message at the top saying something along the lines of:

" 'your-branch' had recent pushes 0 seconds ago - Create a Pull Request "

By clicking the 'Create a Pull Request' button, you can write the PR based on the template provided for you. Remember to read through the instructions thoroughly and check all the required items are provided / completed in your PR.

Along with this, if you have any concerns or queries you should also mention them in your PR so that Shazeel or Emily can have a look into it.

