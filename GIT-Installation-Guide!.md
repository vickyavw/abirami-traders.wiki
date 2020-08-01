* Install git on your machine (Download link - https://git-scm.com/downloads)
* > Open Git Bash.

  > Set a Git username:
   **$ git config --global user.name "Giri M10"**

  > Set a Git email:
   **$ git config --global user.email "girim10@example.com"**
  
  > Confirm that you have set the Git username correctly:
   
  > **$ git config --global user.name**
   
  > ** Giri M10**

* Generate and add SSH Key to your GitHub account ( https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent )

* Copy Clone URL in SSH (Copy this -> git@github.com:vickyavw/AbiramiCalendars.git )

* In Git Bash, go to the preferred location where you want to clone the repository and execute this command:

    **$ git clone git@github.com:vickyavw/AbiramiCalendars.git**

* Some common git commands : 

   **$ git branch (to list branches)**

   **$ git checkout <branch_name> (to switch to branch_name)**

   **$ git status (to list changed files)**

   **$ git add (to add the files to commit)**

   **$ git commit (to make a commit)**

   **$ git push  (to push committed changes to repository)**

* To Merge the changes from 1.0 branch to your branch, execute the following commands

   **$ git checkout 1.0**
 
  **$ git pull --rebase**
 
  **$ git checkout <urBranch>**
 
  **$ git rebase 1.0**

**Note** : View "Gradle Basic Guide!" to learn how to create and deploy the build in localhost